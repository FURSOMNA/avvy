<script setup lang="ts">
import type { SelectItem, TableColumn, TableRow } from '@nuxt/ui';
import { BackofficeCommissionEditSlideover } from '#components';
import type { CommissionStatusType } from '~~/shared/enums/Commissions';

const props = defineProps<{
  commissions: WithCustomer<DeserializedCommission>[];
  loading: boolean;
}>();
const sorting = defineModel<{ id: string; desc: boolean }[]>('sorting', {
  default: () => [{ id: 'created_at', desc: true }],
});
const statusFilter = defineModel<CommissionStatusType[]>('statusFilter', {
  default: () => [],
});
const statusFilterOptions = getAllCommissionStatusValues('SelectItem[]').slice(
  1,
) as SelectItem[];

// Overlays
const overlay = useOverlay();
const editSlideoverOverlay = overlay.create(BackofficeCommissionEditSlideover);

// Clipboard
const clipboard = useClipboard();
const copyCommissionLink = (commissionId: string) => {
  const link = `${window.location.origin}/commission/${commissionId}`;
  clipboard.copy(link);
  useToast().add({
    title: 'Copied commission link to clipboard.',
    duration: 3000,
    color: 'success',
    icon: 'i-lucide-clipboard-check',
  });
};
const copyCommissionId = (commissionId: string) => {
  clipboard.copy(commissionId);
  useToast().add({
    title: 'Copied commission ID to clipboard.',
    duration: 3000,
    color: 'success',
    icon: 'i-lucide-clipboard-check',
  });
};

type DeserializedCommissionWithCustomer = WithCustomer<DeserializedCommission>;
const columns: TableColumn<DeserializedCommissionWithCustomer>[] = [
  {
    id: 'id',
    accessorKey: '_id',
    header: '#',
  },
  {
    id: 'customer',
    header: 'Customer',
  },
  {
    accessorKey: 'status',
    header: () =>
      multiSelectFilterHeader(
        h('span', 'Status'),
        statusFilter.value,
        (value) => (statusFilter.value = value),
        'status',
        statusFilterOptions,
      ),
  },
  {
    accessorKey: 'created_at',
    sortingFn: 'datetime',
    header: ({ column }) => sortingHeader('Created at', column),
  },
  {
    accessorKey: 'updated_at',
    sortingFn: 'datetime',
    header: ({ column }) => sortingHeader('Updated at', column),
  },
];

function onRowSelect(
  _e: Event,
  row: TableRow<DeserializedCommissionWithCustomer>,
) {
  editSlideoverOverlay.open({
    commission_id: row.original._id,
  });
}

function openVrchatProfile(vrcId: string) {
  navigateTo(`https://vrchat.com/home/user/${vrcId}`, {
    external: true,
    open: { target: '_blank' },
  });
}
</script>

<template>
  <UTable
    v-model:sorting="sorting"
    :columns="columns"
    :data="props.commissions"
    :loading="props.loading"
    @select="onRowSelect"
  >
    <template #id-cell="{ row }">
      <div class="flex items-center gap-2">
        <UButton
          icon="i-lucide-link-2"
          size="sm"
          variant="soft"
          color="neutral"
          @click="copyCommissionLink(row.original._id)"
        />
        <UTooltip text="Copy full commission ID" :delay-duration="0">
          <button
            class="font-mono uppercase"
            type="button"
            @click.stop="copyCommissionId(row.original._id)"
          >
            {{ row.original._id.slice(-6) }}
          </button>
        </UTooltip>
      </div>
    </template>
    <template #customer-cell="{ row }">
      <div class="space-x-2">
        <UButton
          v-if="row.original.customer.vrc_id"
          variant="soft"
          color="neutral"
          size="sm"
          icon="i-heroicons-arrow-top-right-on-square-16-solid"
          @click="openVrchatProfile(row.original.customer.vrc_id)"
        />
        <span class="font-semibold">{{ row.original.customer.name }}</span>
      </div>
    </template>
    <template #status-cell="{ row }">
      <SharedCommissionStatusBadge :status="row.original.status" size="md" />
    </template>
    <template #created_at-cell="{ row }">
      {{
        new Date(row.original.created_at).toLocaleString('en-US', {
          day: 'numeric',
          month: 'short',
          year: 'numeric',
          hour: '2-digit',
          minute: '2-digit',
        })
      }}
    </template>
    <template #updated_at-cell="{ row }">
      {{
        new Date(row.original.updated_at).toLocaleString('en-US', {
          day: 'numeric',
          month: 'short',
          year: 'numeric',
          hour: '2-digit',
          minute: '2-digit',
        })
      }}
    </template>
    <template #loading>
      <div class="space-y-3 p-4">
        <USkeleton v-for="row in 4" :key="row" class="h-8 w-full" />
      </div>
    </template>
    <template #empty>No commissions found!</template>
  </UTable>
</template>
