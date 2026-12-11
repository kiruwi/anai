<template>
  <section class="checkout-page container">
    <div class="checkout-page__header">
      <h1>Complete order</h1>
    </div>

    <div v-if="!isCartLoaded" class="checkout-page__loading" role="status">
      <p>Loading your bag…</p>
    </div>

    <div v-else-if="showPaymentRecovery" class="checkout-page__pending" aria-live="polite">
      <p v-if="pendingReference">Order {{ pendingReference }}</p>
      <p>Check the status of this request before trying to pay again.</p>
      <button class="checkout-form__submit" type="button" :disabled="isPaymentLoading" @click="checkPendingPayment">
        {{ isPaymentLoading ? 'Checking payment…' : 'Check payment status' }}
      </button>
      <NuxtLink to="/contact">Contact support</NuxtLink>
    </div>

    <div v-else-if="lines.length" class="checkout-page__layout">
      <form class="checkout-form" @submit.prevent="startPayment">
        <fieldset :disabled="checkoutFieldsDisabled">
          <legend>Contact</legend>
          <label>
            Email address
            <input v-model.trim="customer.email" type="email" autocomplete="email" required />
          </label>
          <label>
            Full name
            <input v-model.trim="customer.name" type="text" autocomplete="name" required />
          </label>
          <label>
            Phone number
            <input v-model.trim="customer.phone" type="tel" autocomplete="tel" required />
          </label>
        </fieldset>

        <fieldset class="checkout-form__delivery-methods" :disabled="checkoutFieldsDisabled">
          <legend>Delivery</legend>
          <label class="checkout-form__delivery-option">
            <input v-model="deliveryMethod" type="radio" value="nairobi-delivery" />
            <span>
              Nairobi delivery
              <small>KES 300</small>
            </span>
          </label>
          <label class="checkout-form__delivery-option">
            <input v-model="deliveryMethod" type="radio" value="town-pickup" />
            <span>
              Pick up in town
              <small>Free</small>
            </span>
          </label>
        </fieldset>

        <fieldset v-if="deliveryMethod === 'nairobi-delivery'" :disabled="checkoutFieldsDisabled">
          <legend>Nairobi address</legend>
          <label>
            Delivery address
            <textarea v-model.trim="customer.address" rows="4" autocomplete="street-address" required />
          </label>
        </fieldset>
        <p v-else class="checkout-form__pickup-note">
          Select town pickup and we will contact you with collection details after payment.
        </p>

        <div class="checkout-form__payment-note">
          <p>
            You will receive an M-Pesa prompt on the phone number above. Enter your M-Pesa PIN
            only in the M-Pesa prompt to complete your order.
          </p>
          <p>
            If you are debited but the confirmation takes longer than expected, use your order
            number below to contact us. Do not submit a second payment request.
          </p>
        </div>

        <button
          class="checkout-form__submit"
          type="submit"
          :disabled="!isPaymentLoading && isPaymentButtonDisabled"
          :aria-disabled="isPaymentButtonDisabled"
          :aria-label="paymentButtonLabel"
        >
          <img
            v-if="showMpesaLogo"
            class="checkout-form__mpesa-logo"
            :src="'/images/mpesa%20logo/mpesa%20logo.svg'"
            alt=""
            aria-hidden="true"
          />
          <span v-else>{{ paymentButtonLabel }}</span>
        </button>
        <div v-if="paymentPending" class="checkout-form__payment-note">
          <p v-if="pendingReference">Order {{ pendingReference }}</p>
          <NuxtLink to="/contact">Contact support</NuxtLink>
        </div>
      </form>

      <aside class="checkout-summary" aria-label="Order summary">
        <h2>Order summary</h2>
        <div class="checkout-summary__items">
          <article v-for="line in lines" :key="line.key" class="checkout-summary__item">
            <img
              v-if="getProductImageUrlForColour(line.product, line.colour)"
              :src="getProductImageUrlForColour(line.product, line.colour)"
              :alt="line.product.name"
              width="72"
              height="90"
              loading="lazy"
              decoding="async"
            />
            <span v-else>Coming soon</span>
            <div>
              <h3>{{ line.product.name }}</h3>
              <p>Qty {{ line.quantity }}</p>
              <p v-if="line.colour" class="checkout-summary__meta">
                <span
                  class="checkout-summary__swatch"
                  :style="{ background: getLineColourValue(line) }"
                  aria-hidden="true"
                />
                Colour {{ line.colour }}
              </p>
              <p v-if="line.size">Size {{ line.size }}</p>
            </div>
            <strong>KES {{ line.lineTotalKes.toLocaleString() }}</strong>
          </article>
        </div>
        <dl>
          <div>
            <dt>Subtotal</dt>
            <dd>KES {{ subtotalKes.toLocaleString() }}</dd>
          </div>
          <div>
            <dt>Delivery</dt>
            <dd>{{ deliverySummary }}</dd>
          </div>
          <div class="checkout-summary__total">
            <dt>Total due now</dt>
            <dd>KES {{ orderTotalKes.toLocaleString() }}</dd>
          </div>
        </dl>
      </aside>
    </div>

    <div v-else class="checkout-page__empty">
      <p>Your bag is empty.</p>
      <NuxtLink to="/shop">Continue shopping</NuxtLink>
    </div>
  </section>
</template>

<script setup lang="ts">
import { useCheckoutSession } from '../../composables/useCheckoutSession'
import { toEcommerceItem, useEcommerceAnalytics } from '../../composables/useEcommerceAnalytics'
import type { NotificationInput } from '../../composables/useNotifications'
import type { EcommercePurchase } from '#shared/lib/ecommerceAnalytics'
import {
  getProductImageUrlForColour,
  getProductColourName,
  getProductColourValue,
  isSizeLabelInStock,
  type ProductColour,
} from '../../data/homeContent'
import {
  createCheckoutNotice,
  getCheckoutErrorStatus,
  mapCheckoutError,
  shouldRecoverCheckout,
} from '#shared/lib/checkoutNotifications'

const { lines, subtotalKes, clearCart, isLoaded: isCartLoaded } = useCart()
const router = useRouter()
const { analyticsReady, trackShoppingEvent, trackPurchase } = useEcommerceAnalytics()
const { notify, dismissNotification } = useNotifications()
const checkoutToastId = 'checkout-payment'
let checkoutActive = true

const showCheckoutToast = (notice: NotificationInput) => {
  if (checkoutActive) notify({ ...notice, id: checkoutToastId, centered: true })
}

onBeforeUnmount(() => {
  checkoutActive = false
  dismissNotification(checkoutToastId)
})

const customer = reactive({
  email: '',
  name: '',
  phone: '',
  address: '',
})
const deliveryMethod = ref<'nairobi-delivery' | 'town-pickup'>('nairobi-delivery')
const isPaymentLoading = ref(false)
const startedPaymentHere = ref(false)
const canResumeCheckout = ref(false)
const {
  pendingReference, idempotencyKey, hasPendingCheckout,
  persistCheckoutSession, clearCheckoutSession, hydrateCheckoutSession,
} = useCheckoutSession()

type CreatePaymentResponse = {
  orderId: string
  reference: string
  amountKes: number
  currency: 'KES'
  checkoutRequestId: string
  customerMessage: string
}

type PaymentStatusResponse = {
  paid: boolean
  status: string
  reference: string
  purchase?: EcommercePurchase
}

const hasMissingSizes = computed(() =>
  lines.value.some((line) => line.product.sizeOptions?.length && !line.size),
)
const hasUnavailableSizes = computed(() =>
  lines.value.some((line) => line.size && !isSizeLabelInStock(line.product, line.size)),
)
const deliveryFeeKes = computed(() => (deliveryMethod.value === 'nairobi-delivery' ? 300 : 0))
const orderTotalKes = computed(() => subtotalKes.value + deliveryFeeKes.value)
const deliverySummary = computed(() =>
  deliveryMethod.value === 'nairobi-delivery' ? 'Nairobi — KES 300' : 'Town pickup — Free',
)
const paymentPending = computed(() => hasPendingCheckout.value && !canResumeCheckout.value)
const showPaymentRecovery = computed(() =>
  paymentPending.value && (!startedPaymentHere.value || !lines.value.length),
)
const checkoutFieldsDisabled = computed(() => isPaymentLoading.value || paymentPending.value)
const isPaymentButtonDisabled = computed(() =>
  isPaymentLoading.value || (!paymentPending.value && (hasMissingSizes.value || hasUnavailableSizes.value)),
)
const showMpesaLogo = computed(
  () => !isPaymentButtonDisabled.value && !paymentPending.value,
)
const paymentButtonLabel = computed(() => {
  if (isPaymentLoading.value) return 'Waiting for M-Pesa confirmation...'
  if (paymentPending.value) return 'Check payment status'

  if (hasMissingSizes.value) {
    return 'Select sizes in bag'
  }

  if (hasUnavailableSizes.value) {
    return 'Not in stock'
  }

  return 'Pay with M-Pesa'
})

const getLineColourValue = (line: { product: { colours: ProductColour[] }; colour?: string }) => {
  const matchingColour = line.product.colours.find(
    (colour: ProductColour) => getProductColourName(colour) === line.colour,
  )

  return matchingColour ? getProductColourValue(matchingColour) : 'transparent'
}

const wait = (milliseconds: number) => new Promise((resolve) => setTimeout(resolve, milliseconds))

const showCheckoutFormError = (title: string, message: string) => showCheckoutToast({
  type: 'error',
  title,
  message,
})

const getIdempotencyKey = () => {
  if (!idempotencyKey.value) {
    idempotencyKey.value = globalThis.crypto.randomUUID()
    persistCheckoutSession()
  }
  return idempotencyKey.value
}

const checkPaymentStatus = (reference: string) =>
  $fetch<PaymentStatusResponse>('/api/checkout/payment-status', {
    method: 'POST',
    body: {
      reference,
      idempotencyKey: analyticsReady.value ? idempotencyKey.value : undefined,
      includePurchase: analyticsReady.value,
    },
  })

const recoverPaymentStatus = (checkoutIdempotencyKey: string) =>
  $fetch<PaymentStatusResponse>('/api/checkout/payment-status', {
    method: 'POST',
    body: { idempotencyKey: checkoutIdempotencyKey, includePurchase: analyticsReady.value },
  })

const completePayment = async (reference: string) => {
  const navigationFailure = await router.push({ path: '/checkout/success', query: { reference } })
  clearCart()
  clearCheckoutSession()
  dismissNotification(checkoutToastId)
  if (!navigationFailure) {
    notify({ type: 'success', title: 'Payment confirmed', message: `Order ${reference}`, centered: true })
  }
  await refreshNuxtData('anai-live-inventory-request')
}

const handlePaymentStatus = async (
  payment: PaymentStatusResponse,
  reference: string,
) => {
  if (payment.paid) {
    if (payment.purchase) trackPurchase(payment.purchase)
    await completePayment(reference)
    return true
  }

  if (payment.status === 'cancelled') {
    await refreshNuxtData('anai-live-inventory-request')
    clearCheckoutSession()
    showCheckoutToast(createCheckoutNotice('cancelled'))
    return true
  }

  if (payment.status === 'failed') {
    await refreshNuxtData('anai-live-inventory-request')
    clearCheckoutSession()
    showCheckoutToast(createCheckoutNotice('failed'))
    return true
  }

  return false
}

const waitForPaymentConfirmation = async (reference: string) => {
  for (let attempt = 0; attempt < 20; attempt += 1) {
    await wait(3_000)
    const payment = await checkPaymentStatus(reference)

    if (await handlePaymentStatus(payment, reference)) {
      return false
    }
  }

  showCheckoutToast(createCheckoutNotice('processing', { reference }))
  return false
}

const startPayment = async () => {
  if (isPaymentLoading.value) return
  if (paymentPending.value) return checkPendingPayment()

  if (!lines.value.length) {
    showCheckoutFormError(
      'Your bag is empty',
      'Add an item to your bag before starting payment.',
    )
    return
  }

  if (hasMissingSizes.value) {
    showCheckoutFormError(
      'Select item sizes',
      'Choose a size for every item in your bag before checkout.',
    )
    return
  }

  if (hasUnavailableSizes.value) {
    showCheckoutFormError(
      'Size unavailable',
      'Return to your bag and choose an available size before checkout.',
    )
    return
  }

  isPaymentLoading.value = true
  startedPaymentHere.value = true
  canResumeCheckout.value = false

  try {
    showCheckoutToast(createCheckoutNotice('sending'))
    const payment = await $fetch<CreatePaymentResponse>('/api/checkout/create-payment', {
      method: 'POST',
      body: {
        customer,
        deliveryMethod: deliveryMethod.value,
        idempotencyKey: getIdempotencyKey(),
        items: lines.value.map((line) => ({
          slug: line.slug,
          quantity: line.quantity,
          size: line.size,
          color: line.colour,
        })),
      },
    })

    pendingReference.value = payment.reference
    persistCheckoutSession()
    showCheckoutToast(createCheckoutNotice('check-phone'))
    await waitForPaymentConfirmation(payment.reference)
  } catch (error) {
    const recoveryIsNeeded = shouldRecoverCheckout(error)
    let paymentMayHaveStarted = Boolean(pendingReference.value)

    if (recoveryIsNeeded && idempotencyKey.value) {
      try {
        const recoveredPayment = await recoverPaymentStatus(idempotencyKey.value)
        pendingReference.value = recoveredPayment.reference
        persistCheckoutSession()

        if (await handlePaymentStatus(recoveredPayment, recoveredPayment.reference)) {
          return
        }

        showCheckoutToast(createCheckoutNotice('processing', {
          reference: recoveredPayment.reference,
        }))
        await waitForPaymentConfirmation(recoveredPayment.reference)
        return
      } catch (recoveryError) {
        paymentMayHaveStarted = getCheckoutErrorStatus(recoveryError) !== 404
        // Preserve the original request error if the checkout cannot be recovered.
      }
    }

    showCheckoutToast(mapCheckoutError(error, {
      reference: pendingReference.value,
      paymentMayHaveStarted,
    }))
    if (!paymentMayHaveStarted && (!recoveryIsNeeded || getCheckoutErrorStatus(error) === 404)) clearCheckoutSession()
  } finally {
    isPaymentLoading.value = false
  }
}

const checkPendingPayment = async () => {
  isPaymentLoading.value = true
  showCheckoutToast(createCheckoutNotice('checking', { reference: pendingReference.value }))
  try {
    const payment = pendingReference.value
      ? await checkPaymentStatus(pendingReference.value)
      : await recoverPaymentStatus(idempotencyKey.value)
    pendingReference.value = payment.reference
    persistCheckoutSession()
    if (!await handlePaymentStatus(payment, payment.reference)) {
      showCheckoutToast(createCheckoutNotice('processing', { reference: payment.reference }))
    }
  } catch (error) {
    // Reuse the same key if creation never arrived; SQL serializes concurrent retries.
    if (getCheckoutErrorStatus(error) === 404 && !pendingReference.value) canResumeCheckout.value = true
    showCheckoutToast(mapCheckoutError(error, { reference: pendingReference.value, paymentMayHaveStarted: true }))
  } finally {
    isPaymentLoading.value = false
  }
}

onMounted(() => {
  hydrateCheckoutSession()
  if (hasPendingCheckout.value) void checkPendingPayment()

  let checkoutTracked = false
  const checkoutVisible = computed(() => isCartLoaded.value &&
    (!hasPendingCheckout.value || canResumeCheckout.value) && lines.value.length > 0)
  watch([analyticsReady, checkoutVisible], ([ready, visible]) => {
    if (!ready || !visible || checkoutTracked) return
    checkoutTracked = trackShoppingEvent('begin_checkout', lines.value.map((line) =>
      toEcommerceItem(line.product, line.quantity, line.colour, line.size)))
  }, { immediate: true })
})
</script>

<style scoped>
.checkout-page {
  padding: var(--space-2xl) 0;
}

.checkout-page__header {
  display: grid;
  gap: var(--space-sm);
  margin-bottom: var(--space-xl);
}

.checkout-page__empty p,
.checkout-page__loading p {
  margin: 0;
  color: var(--colour-muted);
  text-transform: uppercase;
}

h1 {
  margin: 0;
  font-size: clamp(5.2rem, 8vw, 10rem);
  line-height: 0.92;
  text-align: start;
}

.checkout-page__layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(30rem, 42rem);
  gap: var(--space-xl);
  align-items: start;
}

.checkout-form,
.checkout-summary {
  display: grid;
  gap: var(--space-lg);
}

.checkout-form fieldset {
  display: grid;
  gap: var(--space-md);
  border: 1px solid var(--colour-border);
  margin: 0;
  padding: var(--space-md);
}

.checkout-form legend,
.checkout-summary h2 {
  padding: 0;
  font-size: 1.8rem;
  font-weight: 600;
}

.checkout-form label {
  display: grid;
  gap: var(--space-xs);
  color: var(--colour-muted);
  font-size: 1.2rem;
  text-transform: uppercase;
}

.checkout-form input:not([type='radio']),
.checkout-form textarea {
  width: 100%;
  border: 1px solid var(--colour-border);
  border-radius: 0;
  padding: 1.2rem;
  color: var(--colour-black);
  background: var(--colour-surface);
  font-size: 1.6rem;
  text-transform: none;
}

.checkout-form__delivery-methods {
  gap: var(--space-sm);
}

.checkout-form__delivery-option {
  grid-template-columns: auto 1fr;
  gap: var(--space-sm);
  align-items: center;
  border: 1px solid var(--colour-border);
  padding: var(--space-sm);
  color: var(--colour-black);
  cursor: pointer;
  text-transform: none;
}

.checkout-form__delivery-option input {
  width: 1.6rem;
  height: 1.6rem;
  margin: 0;
  accent-color: var(--colour-black);
}

.checkout-form__delivery-option span {
  display: flex;
  justify-content: space-between;
  gap: var(--space-md);
}

.checkout-form__delivery-option small {
  color: var(--colour-muted);
  font-size: inherit;
}

.checkout-form__pickup-note {
  margin: 0;
  border: 1px solid var(--colour-border);
  padding: var(--space-md);
  color: var(--colour-muted);
}

.checkout-form__submit,
.checkout-page__empty a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1px solid var(--colour-black);
  padding: 1.2rem 1.6rem;
  color: var(--colour-white);
  background: var(--colour-black);
  cursor: pointer;
  text-transform: uppercase;
}

.checkout-form__mpesa-logo {
  width: clamp(10.5rem, 28vw, 13rem);
  max-width: 100%;
  height: auto;
  object-fit: contain;
}

.checkout-form .checkout-form__submit {
  min-block-size: 4.6rem;
}

.checkout-form__submit:disabled,
.checkout-form__submit[aria-disabled='true'] {
  border-color: var(--colour-border);
  color: var(--colour-muted);
  background: var(--colour-border);
  cursor: not-allowed;
}

.checkout-form__payment-note {
  display: grid;
  gap: var(--space-xs);
  border: 1px solid var(--colour-border);
  padding: var(--space-md);
  color: var(--colour-muted);
  font-size: var(--copy-font-size);
}

.checkout-form__payment-note p {
  margin: 0;
}

.checkout-summary {
  position: sticky;
  top: 9.6rem;
  border: 1px solid var(--colour-border);
  padding: var(--space-md);
}

.checkout-summary h2,
.checkout-summary h3,
.checkout-summary p,
.checkout-summary dl {
  margin: 0;
}

.checkout-summary__items {
  display: grid;
  gap: var(--space-md);
}

.checkout-summary__item {
  display: grid;
  grid-template-columns: 7.2rem minmax(0, 1fr) auto;
  gap: var(--space-sm);
  align-items: center;
}

.checkout-summary__item img,
.checkout-summary__item span {
  width: 7.2rem;
  aspect-ratio: 4 / 5;
}

.checkout-summary__item img {
  object-fit: cover;
}

.checkout-summary__item span {
  display: grid;
  place-items: center;
  background: var(--colour-border);
  color: var(--colour-muted);
  font-size: 0.9rem;
  letter-spacing: 0.08em;
  text-align: center;
  text-transform: uppercase;
}

.checkout-summary__item h3 {
  font-size: 1.4rem;
  text-transform: none;
}

.checkout-summary__item p {
  color: var(--colour-muted);
  font-size: var(--copy-font-size);
  text-transform: uppercase;
}

.checkout-summary__meta {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.checkout-summary__swatch {
  display: inline-block;
  flex: 0 0 1.1rem;
  width: 1.1rem;
  height: 1.1rem;
  aspect-ratio: 1;
  box-sizing: border-box;
  border: 1px solid var(--colour-border);
  border-radius: 50%;
}

.checkout-summary dl {
  display: grid;
  gap: var(--space-sm);
  border-top: 1px solid var(--colour-border);
  padding-top: var(--space-md);
}

.checkout-summary dl div {
  display: flex;
  justify-content: space-between;
  gap: var(--space-md);
}

.checkout-summary dt {
  color: var(--colour-muted);
}

.checkout-summary dd {
  margin: 0;
  text-align: end;
}

.checkout-summary__total {
  font-weight: 600;
}

.checkout-page__empty {
  display: grid;
  justify-items: start;
  gap: var(--space-md);
}

.checkout-page__loading {
  min-height: 24rem;
}

.checkout-page__empty a {
  color: var(--colour-black);
  background: var(--colour-surface);
}

@media (max-width: 840px) {
  .checkout-page__layout {
    grid-template-columns: 1fr;
  }

  .checkout-summary {
    position: static;
  }
}
</style>
