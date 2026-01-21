<template>
  <div class="mt-6 px-3 sm:px-10">
    <div v-if="customerResource.loading" class="flex justify-center items-center py-12">
      <LoadingIndicator class="h-6 w-6" />
      <span class="ml-2 text-ink-gray-5">Loading customers...</span>
    </div>

    <div v-else class="overflow-x-auto">
      <table class="min-w-full bg-white shadow rounded border border-outline-gray-modals">
        <thead>
          <tr class="bg-surface-gray-1 border-b border-outline-gray-modals">
            <th class="py-3 px-4 text-left text-sm font-medium text-ink-gray-8">First Name</th>
            <th class="py-3 px-4 text-left text-sm font-medium text-ink-gray-8">Status</th>
            <th class="py-3 px-4 text-left text-sm font-medium text-ink-gray-8">Mobile No</th>
            <th class="py-3 px-4 text-left text-sm font-medium text-ink-gray-8">Email ID</th>
          </tr>
        </thead>

        <tbody>
          <tr
            v-for="customer in customers"
            :key="customer.name"
            class="border-b border-outline-gray-modals hover:bg-surface-gray-1 transition-colors"
          >
            <td class="py-3 px-4 text-sm text-ink-gray-8">{{ customer.first_name || '-' }}</td>
            <td class="py-3 px-4 text-sm text-ink-gray-8">
              <span class="px-2 py-1 rounded text-xs font-medium"
                    :class="customer.status === 'Active' ? 'bg-green-100 text-green-800' : 'bg-gray-100 text-gray-800'">
                {{ customer.status || '-' }}
              </span>
            </td>
            <td class="py-3 px-4 text-sm text-ink-gray-8">{{ customer.mobile_no || '-' }}</td>
            <td class="py-3 px-4 text-sm text-ink-gray-8">{{ customer.email || '-' }}</td>
          </tr>

          <tr v-if="!customers.length && !customerResource.loading">
            <td colspan="4" class="text-center py-8 text-ink-gray-4">
              <LeadsIcon name="inbox" class="h-10 w-10 mx-auto mb-2" />
              <p>No customers found</p>
            </td>
          </tr>
        </tbody>
      </table>

      <!-- Pagination -->
      <div v-if="totalCustomers > 0" class="mt-4 mb-10 flex items-center justify-between">
        <div class="text-sm text-ink-gray-5">
          Showing {{ startIndex + 1 }} to {{ endIndex }} of {{ totalCustomers }} customers
        </div>
        
        <div class="flex items-center gap-2">
          <Button
            variant="outline"
            :disabled="page === 1 || customerResource.loading"
            @click="goToPreviousPage"
          >
            Previous
          </Button>

          <span class="text-sm text-ink-gray-8 px-3">Page {{ page }} of {{ totalPages }}</span>

          <Button
            variant="outline"
            :disabled="page >= totalPages || customerResource.loading"
            @click="goToNextPage"
          >
            Next
          </Button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { createResource, Button } from 'frappe-ui'
import LeadsIcon from '@/components/Icons/LeadsIcon.vue'
import LoadingIndicator from '@/components/Icons/LoadingIndicator.vue'

const page = ref(1)
const pageSize = ref(10)

// Create resource with params for pagination
const customerResource = createResource({
  url: 'crm.fcrm.doctype.crm_customer.crm_customer.get_customer_details',
  params: {
    page: page.value,
    page_size: pageSize.value,
  },
  auto: true,
  onSuccess(data) {
    console.log('Customer data loaded:', data)
  },
  onError(err) {
    console.error('Failed to fetch customers:', err)
  },
})

// Extract customers and total count from API response
const customers = computed(() => {
  // If your API returns { customers: [...], total: 100 }
  return customerResource.data?.customers || customerResource.data || []
})

const totalCustomers = computed(() => {
  // If your API returns total count
  return customerResource.data?.total || customers.value.length
})

const totalPages = computed(() => Math.ceil(totalCustomers.value / pageSize.value))

const startIndex = computed(() => (page.value - 1) * pageSize.value)

const endIndex = computed(() => Math.min(startIndex.value + pageSize.value, totalCustomers.value))

// Function to go to next page
function goToNextPage() {
  if (page.value < totalPages.value) {
    page.value++
    fetchCustomers()
  }
}

// Function to go to previous page
function goToPreviousPage() {
  if (page.value > 1) {
    page.value--
    fetchCustomers()
  }
}

// Fetch customers with updated params
function fetchCustomers() {
  customerResource.update({
    params: {
      page: page.value,
      page_size: pageSize.value,
    },
  })
  customerResource.reload()
}

// Watch for page or pageSize changes (optional, for direct changes)
watch([page, pageSize], () => {
  fetchCustomers()
})
</script>