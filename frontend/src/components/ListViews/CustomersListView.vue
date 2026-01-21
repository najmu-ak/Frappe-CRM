<template>
  <ListView :class="$attrs.class" :columns="columns" :rows="rows" :options="{
    getRowRoute: (row) => ({
      name: 'Customer',
      params: { customerId: row.name },
      query: { view: route.query.view, viewType: route.params.viewType },
    }),
    selectable: options.selectable,
    showTooltip: options.showTooltip,
    resizeColumn: options.resizeColumn,
  }" row-key="name" @update:selections="(selections) => emit('selectionsChanged', selections)">
    <ListHeader class="sm:mx-5 mx-3" @columnWidthUpdated="emit('columnWidthUpdated')">
      <ListHeaderItem v-for="column in columns" :key="column.key" :item="column"
        @columnWidthUpdated="emit('columnWidthUpdated', column)">
        <Button v-if="column.key == '_liked_by'" variant="ghosted" class="!h-4"
          :class="isLikeFilterApplied ? 'fill-red-500' : 'fill-white'" @click="() => emit('applyLikeFilter')">
          <HeartIcon class="h-4 w-4" />
        </Button>
      </ListHeaderItem>
    </ListHeader>
    <ListRows :rows="rows" v-slot="{ idx, column, item, row }" doctype="CRM Customer">
      <div v-if="column.key === '_assign'" class="flex items-center">
        <MultipleAvatar :avatars="item" size="sm" @click="
          (event) =>
            emit('applyFilter', {
              event,
              idx,
              column,
              item,
              firstColumn: columns[0],
            })
        " />
      </div>
      <div v-else-if="column.key === 'status'">
        <Dropdown :options="statusOptions(
          'customer',
          customStatuses,
          (field, value) => updateField('status', field)
        )" placement="bottom-start" @click.stop.prevent>
          <template #default="{ open }">
            <Button class="text-nowrap" :label="item?.label" :iconRight="open ? 'chevron-up' : 'chevron-down'"
              :class="getCustomerStatus(item?.label)?.color"
              @click="setCurrentId(row.name),customerData = row">
              <template #prefix>
                <IndicatorIcon :class="getCustomerStatus(item?.label)?.color" />
              </template>
            </Button>
          </template>
        </Dropdown>
      </div>



      <ListRowItem v-else :item="item" :align="column.align">
        <template #prefix>

          <div v-if="column.key === 'customer_name'">
            <Avatar v-if="item?.label" :image="item.image" :label="item.image_label" size="sm" />
          </div>


          <!--
    <div v-else-if="column.key === 'customer_owner'">
      <Avatar
        v-if="item?.full_name"
        :image="item.user_image"
        :label="item.full_name"
        size="sm"
      />
    </div>
    -->

          <div v-else-if="column.key === 'mobile_no'">
            <PhoneIcon class="h-4 w-4" />
          </div>
        </template>
      </ListRowItem>

    </ListRows>
    <ListSelectBanner>
      <template #actions="{ selections, unselectAll }">
        <Dropdown :options="listBulkActionsRef.bulkActions(selections, unselectAll)">
          <Button icon="more-horizontal" variant="ghost" />
        </Dropdown>
      </template>
    </ListSelectBanner>
  </ListView>
  <ListFooter v-if="pageLengthCount" class="border-t sm:px-5 px-3 py-2" v-model="pageLengthCount" :options="{
    rowCount: options.rowCount,
    totalCount: options.totalCount,
  }" @loadMore="emit('loadMore')" />
  <ListBulkActions ref="listBulkActionsRef" v-model="list" doctype="CRM Customer" />
</template>

<script setup>
import HeartIcon from '@/components/Icons/HeartIcon.vue'
import IndicatorIcon from '@/components/Icons/IndicatorIcon.vue'
import PhoneIcon from '@/components/Icons/PhoneIcon.vue'
import MultipleAvatar from '@/components/MultipleAvatar.vue'
import ListBulkActions from '@/components/ListBulkActions.vue'
import ListRows from '@/components/ListViews/ListRows.vue'

import {
  Avatar,
  ListView,
  ListHeader,
  ListHeaderItem,
  ListSelectBanner,
  ListRowItem,
  ListFooter,
  Dropdown,
  Tooltip,
  createResource,
} from 'frappe-ui'
import { ref, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { statusesStore } from '@/stores/statuses'
import { globalStore } from '@/stores/global'

const props = defineProps({
  rows: {
    type: Array,
    required: true,
  },
  columns: {
    type: Array,
    required: true,
  },
  options: {
    type: Object,
    default: () => ({
      selectable: true,
      showTooltip: true,
      resizeColumn: false,
      totalCount: 0,
      rowCount: 0,
    }),
  },
})

const route = useRoute()


const pageLengthCount = defineModel()
const list = defineModel('list')

const isLikeFilterApplied = computed(() => {
  return list.value.params?.filters?._liked_by ? true : false
})


function isLiked(item) {
  if (item) {
    let likedByMe = JSON.parse(item)
    return likedByMe.includes(user)
  }
}

watch(pageLengthCount, (val, old_value) => {
  if (val === old_value) return
  emit('updatePageCount', val)
})

const listBulkActionsRef = ref(null)

defineExpose({
  customListActions: computed(
    () => listBulkActionsRef.value?.customListActions,
  ),
})

const customerId = ref(null)
const customerData = ref({})
const customStatuses = ref([])

const setCurrentId = (id) => {
  customerId.value = id
}


const { $dialog } = globalStore()

const statusesStoreRef = statusesStore()

function getCustomerStatus(name) {
  return statusesStoreRef.getCustomerStatus(name)
}

function statusOptions(doctype, statuses = [], trigger) {
  console.log("Status", doctype, statuses, trigger)
  return statusesStoreRef.statusOptions(doctype, statuses, trigger)
}


async function updateField(fieldname, value) {
  if (fieldname !== 'status' || !customerId.value) return

  $dialog({
    title: __('Confirm Update'),
    message: __(`Are you sure you want to update "Status" to "${value}"?`),
    actions: [
      {
        label: __('Update'),
        variant: 'solid',
        async onClick(close) {
          close()
          updateCustomer(fieldname, value, customerId.value)
        },
      },
      {
        label: __('Cancel'),
        variant: 'outline',
        onClick: (close) => close(),
      },
    ],
  })
}



function updateCustomer(fieldname, value, customerId) {
  console.log('Updating:', customerId, fieldname, value)

  createResource({
    url: 'frappe.client.set_value',
    params: {
      doctype: 'CRM Customer',
      name: customerId,
      fieldname,
      value,
    },
    auto: true,

    onSuccess: () => {
      // createToast({
      //   title: __('Customer updated'),
      //   icon: 'check',
      //   iconClasses: 'text-green-600',
      // })

      emit('updateReload')

      if (
        fieldname === 'status' &&
        ['New', 'Contacted', 'Nurture', 'Qualified', 'Unqualified'].includes(value)
      ) {
        showTask()
      }
    },

    onError: (err) => {
      // createToast({
      //   title: __('Error updating customer'),
      //   text: __(err.messages?.[0] || err.message),
      //   icon: 'x',
      //   iconClasses: 'text-red-600',
      // })
    },
  })
}



const emit = defineEmits([
  'loadMore',
  'updatePageCount',
  'columnWidthUpdated',
  'applyFilter',
  'applyLikeFilter',
  'likeDoc',
  'selectionsChanged',
  'updateReload',
])

</script>
