<script setup lang="ts">
import AppLayout from '@/layouts/AppLayout.vue';
import { index } from '@/routes/kanban';
import { type BreadcrumbItem } from '@/types';
import { Head } from '@inertiajs/vue3';
import { ref } from 'vue'
import { VueDraggable } from 'vue-draggable-plus'
const list1 = ref([
  {
    name: 'Joao',
    id: '1'
  },
  {
    name: 'Jean',
    id: '2'
  },
  {
    name: 'Johanna',
    id: '3'
  },
  {
    name: 'Juan',
    id: '4'
  }
])
const list2 = ref(
  list1.value.map(item => ({
    name: `${item.name}-2`,
    id: `${item.id}-2`
  }))
)
function onUpdate() {
  console.log('update')
}
function onAdd() {
  console.log('add')
}
function remove() {
  console.log('remove')
}

const kanbanColumns = ref([
    {
        name: 'backlog', 
        slug: 'backlog', 
        tickets: [
            {id: 1, title: "ticket 1"},
            {id: 2, title: "ticket 2"},
            {id: 3, title: "ticket 3"}
        ]
    },
    {name: 'To Do', slug: 'to-do',  tickets: [
            {id: 1, title: "ticket 1"},
            {id: 2, title: "ticket 2"},
            {id: 3, title: "ticket 3"}
        ]},
    {name: 'In progress', slug: 'in-progress',  tickets: [
            {id: 1, title: "ticket 1"},
            {id: 2, title: "ticket 2"},
            {id: 3, title: "ticket 3"}
        ]},
    {name: 'Done', slug: 'done',  tickets: [
            {id: 1, title: "ticket 1"},
            {id: 2, title: "ticket 2"},
            {id: 3, title: "ticket 3"}
        ]},
    {name: 'Testing', slug: 'testing',  tickets: [
            {id: 1, title: "ticket 1"},
            {id: 2, title: "ticket 2"},
            {id: 3, title: "ticket 3"}
        ]}
]);

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Kanban',
        href: index().url,
    },
];
</script>

<template>
    <Head title="Kanban board" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        >
        <div class="grid h-full w-full grid-cols-[repeat(5,_minmax(300px,_1fr))] gap-4">
            <div v-for="col in kanbanColumns" :key="col.slug" class="w-full flex flex-1 flex-col ">
                <div class="flex flex-col gap-2">
                    <h2 class="track-wide text-xs font-medium uppercase text-muted-foreground">{{ col.name }}</h2>
                    <VueDraggable class="flex h-full flex-1 flex-col gap-2 rounded-lg border border-dashed border-muted bg-muted/20 p-4"
                    :animation="150"
                    v-model="col.tickets"
                    ghostClass="ghost"
                    group="people"
                    @update="onUpdate"
                    @add="onAdd"
                    @remove="remove"
                    >
                    <div v-for="ticket in col.tickets"
                    :key="ticket.id"
                    class="cursor-move h-auto bg-gray-500/5 rounded p-3"
                    >
                        <h3
                            class="font-bold text-white text-sm px-2 py-1 rounded"
                        >
                            {{ ticket.title }}
                        </h3>
                    </div>
                </VueDraggable>
                </div>
            </div>

        </div>
           
            <!-- <div class="flex">
    <VueDraggable
      class="flex flex-col gap-2 p-4 w-300px h-300px m-auto bg-gray-500/5 rounded overflow-auto"
      v-model="list1"
      
      
      
      
    >
      <div
        v-for="item in list1"
        :key="item.id"
        
      >
        {{ item.name }}
      </div>
    </VueDraggable>
    <VueDraggable
      class="flex flex-col gap-2 p-4 w-300px h-300px m-auto bg-gray-500/5 rounded overflow-auto"
      v-model="list2"
      animation="150"
      group="people"
      ghostClass="ghost"
      @update="onUpdate"
      @add="onAdd"
      @remove="remove"
    >
      <div
        v-for="item in list2"
        :key="item.id"
        class="cursor-move h-30 bg-gray-500/5 rounded p-3"
      >
        {{ item.name }}
      </div>
    </VueDraggable>
  </div>
  <div class="flex justify-between">
    <preview-list :list="list1" />
    <preview-list :list="list2" />
  </div> -->
        </div>
    </AppLayout>
</template> 