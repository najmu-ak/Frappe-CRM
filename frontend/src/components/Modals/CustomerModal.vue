<template>
  <Dialog v-model="show" :options="{ size: '3xl' }">
    <template #body>
      <div class="bg-surface-modal px-4 pb-6 pt-5 sm:px-6">
        <div class="mb-5 flex items-center justify-between">
          <div>
            <h3 class="text-2xl font-semibold leading-6 text-ink-gray-9">
              {{ __('Create Customer') }}
            </h3>
          </div>
          <div class="flex items-center gap-1">
            <Button
              v-if="isManager() && !isMobileView"
              variant="ghost"
              class="w-7"
              :tooltip="__('Edit fields layout')"
              :icon="EditIcon"
              @click="openQuickEntryModal"
            />
            <Button
              variant="ghost"
              class="w-7"
              @click="show = false"
              icon="x"
            />
          </div>
        </div>
        <div>
          <FieldLayout v-if="tabs.data" :tabs="tabs.data" :data="customer.doc" doctype="CRM Customer" />

          <ErrorMessage class="mt-4" v-if="error" :message="__(error)" />
        </div>
      </div>
      <div class="px-4 pb-7 pt-4 sm:px-6">
        <div class="flex flex-row-reverse gap-2">
          <Button
            variant="solid"
            :label="__('Create')"
            :loading="isCustomerCreating"
            @click="createNewCustomer"
          />
        </div>
      </div>
    </template>
  </Dialog>
</template>

<script setup>
import EditIcon from '@/components/Icons/EditIcon.vue'
import FieldLayout from '@/components/FieldLayout/FieldLayout.vue'
import { usersStore } from '@/stores/users'
import { statusesStore } from '@/stores/statuses'
import { sessionStore } from '@/stores/session'
import { isMobileView } from '@/composables/settings'
import { showQuickEntryModal, quickEntryProps } from '@/composables/modals'
import { capture } from '@/telemetry'
import { createResource } from 'frappe-ui'
import { useOnboarding } from 'frappe-ui/frappe'
import { useDocument } from '@/data/document'
import { computed, onMounted, ref, nextTick } from 'vue'
import { useRouter } from 'vue-router'

const props = defineProps({
  defaults: Object,
})

const { user } = sessionStore()
const { getUser, isManager } = usersStore()
const { getCustomerStatus, statusOptions } = statusesStore()
const { updateOnboardingStep } = useOnboarding('frappecrm')

const show = defineModel()
const router = useRouter()
const error = ref(null)
const isCustomerCreating = ref(false)

const { document: customer, triggerOnBeforeCreate } = useDocument('CRM Customer')

const customerStatuses = computed(() => {
  let statuses = statusOptions('customer')
  if (!customer.doc.status) {
    customer.doc.status = statuses?.[0]?.value
  }
  return statuses
})

const tabs = createResource({
  url: 'crm.fcrm.doctype.crm_fields_layout.crm_fields_layout.get_fields_layout',
  cache: ['QuickEntry', 'CRM Customer'],
  params: { doctype: 'CRM Customer', type: 'Quick Entry' },
  auto: true,
  transform: (_tabs) => {
    return _tabs.forEach((tab) => {
      tab.sections.forEach((section) => {
        section.columns.forEach((column) => {
          column.fields.forEach((field) => {
            if (field.fieldname === 'status') {
              field.fieldtype = 'Select'
            field.options = customerStatuses.value
            field.prefix = getCustomerStatus(customer.doc.status).color
          }

          if (field.fieldtype === 'Table') {
            customer.doc[field.fieldname] = []
          }
        })
      })
    })
  })
}
})

const createCustomer = createResource({
  url: 'frappe.client.insert',
})

async function createNewCustomer() {
  if (customer.doc.website && !customer.doc.website.startsWith('http')) {
    customer.doc.website = 'https://' + customer.doc.website
  }

  await triggerOnBeforeCreate?.()

  createCustomer.submit(
    {
      doc: {
        doctype: 'CRM Customer',
        ...customer.doc,
      },
    },
    {
      validate() {
        error.value = null
        if (!customer.doc.first_name) {
          error.value = __('Customer Name is mandatory')
          return error.value
        }
        // if (customer.doc.annual_revenue) {
        //   if (typeof customer.doc.annual_revenue === 'string') {
        //     customer.doc.annual_revenue = customer.doc.annual_revenue.replace(/,/g, '')
        //   } else if (isNaN(customer.doc.annual_revenue)) {
        //     error.value = __('Annual Revenue should be a number')
        //     return error.value
        //   }
        // }
        if (
          customer.doc.mobile_no &&
          isNaN(customer.doc.mobile_no.replace(/[-+() ]/g, ''))
        ) {
          error.value = __('Mobile No should be a number')
          return error.value
        }
        if (customer.doc.email && !customer.doc.email.includes('@')) {
          error.value = __('Invalid Email')
          return error.value
        }
        if (!customer.doc.status) {
          error.value = __('Status is required')
          return error.value
        }
        isCustomerCreating.value = true
      },
      onSuccess(data) {
        capture('customer_created')
        isCustomerCreating.value = false
        show.value = false
        router.push({ name: 'Customer', params: { customerId: data.name } })
        updateOnboardingStep('create_first_customer', true, false, () => {
          localStorage.setItem('firstCustomer' + user, data.name)
        })
      },
      onError(err) {
        isCustomerCreating.value = false
        if (!err.messages) {
          error.value = err.message
          return
        }
        error.value = err.messages.join('\n')
      },
    },
  )
}

function openQuickEntryModal() {
  showQuickEntryModal.value = true
  quickEntryProps.value = { doctype: 'CRM Customer' }
  nextTick(() => (show.value = false))
}

onMounted(() => {
  customer.doc = { no_of_employees: '1-10' }
  Object.assign(customer.doc, props.defaults || {})

  if (!customer.doc?.customer_owner) {
    customer.doc.customer_owner = getUser().name
  }
  if (!customer.doc?.status && customerStatuses.value[0]?.value) {
    customer.doc.status = customerStatuses.value[0].value
  }
})
</script>
