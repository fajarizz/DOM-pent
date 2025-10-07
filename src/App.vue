<script setup>
import data from "@/data.js";
import {computed, ref, watch} from "vue";

const selectedId = ref(null);
const isWiping = ref(false);
// One source of truth for timing
const DURATION = 800; // ms, pick a number and stick to it
const isTransitioning = ref(false);
const items = ref(data.map(item => ({...item})))

const editingField = ref(null)
const draft = ref(null)

const empty = { name: "", street: "", city: "", state: "", country: "", telephone: "", birthdate: "" };

const handleClick = id => {
  if (isTransitioning.value) return;
  // bug: you compared against the ref, not its value
  if (id === selectedId.value && selectedItem.value) return;

  isWiping.value = true;

  setTimeout(() => {
    isTransitioning.value = true;
    selectedId.value = id;
  }, DURATION / 2);

  setTimeout(() => {
    isTransitioning.value = false;
    isWiping.value = false;
  }, DURATION);
};

const selectedItem = computed(() =>
    items.value.find(item => item.id === selectedId.value) ?? empty,
);

const selectItem = (id) => {
  if (id === selectedId.value) return;
  commitEdit()
  selectedId.value = id;
}

const startEdit = (field) => {
  if (!selectedItem.value) return
  editingField.value = field
  draft.value = selectedItem.value[field] ?? ""
  requestAnimationFrame(() => {
    const el = document.querySelector(`input[data-field="${field}"]`)
    el?.focus()
    el?.select()
  })
}

const commitEdit = () => {
  if (!selectedItem.value || !editingField.value) return
  selectedItem.value[editingField.value] = draft.value
  editingField.value = null
  draft.value = ""
}

const cancelEdit = () => {
  editingField.value = null
  draft.value = ""
}

watch(selectedId, () => commitEdit())
</script>

<template>
  <main class="wrapper">
    <!-- left: list -->
    <div class="wrapper-item">
      <ul class="arrow-list">
        <li
            v-for="item in items"
            :key="item.id"
            :class="{ active: selectedId === item.id }"
            @click="handleClick(item.id)"
        >
          {{ item.name }}
        </li>
      </ul>
    </div>

    <hr class="hr"/>

    <!-- right: details with inline edit -->
    <div class="wrapper-item">
      <div v-if="selectedItem" class="gap-medium">
        <p class="row" :class="{ wiping: isWiping }">
          <strong>Name:</strong>
          <span
              v-if="editingField !== 'name'"
              class="value"
              @click="startEdit('name')"
          >
            {{ selectedItem.name || '—' }}
          </span>
          <input
              v-else
              class="edit"
              v-model="draft"
              data-field="name"
              @keyup.enter="commitEdit"
              @keydown.esc="cancelEdit"
              @blur="commitEdit"
          />
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>Street:</strong>
          <span v-if="editingField !== 'street'" class="value" @click="startEdit('street')">
            {{ selectedItem.street || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="street"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>City:</strong>
          <span v-if="editingField !== 'city'" class="value" @click="startEdit('city')">
            {{ selectedItem.city || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="city"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>State:</strong>
          <span v-if="editingField !== 'state'" class="value" @click="startEdit('state')">
            {{ selectedItem.state || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="state"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>Country:</strong>
          <span v-if="editingField !== 'country'" class="value" @click="startEdit('country')">
            {{ selectedItem.country || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="country"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>Telephone:</strong>
          <span v-if="editingField !== 'telephone'" class="value" @click="startEdit('telephone')">
            {{ selectedItem.telephone || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="telephone"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>

        <p class="row" :class="{ wiping: isWiping }">
          <strong>Birthday:</strong>
          <span v-if="editingField !== 'birthdate'" class="value" @click="startEdit('birthdate')">
            {{ selectedItem.birthdate || '—' }}
          </span>
          <input v-else class="edit" v-model="draft" data-field="birthdate"
                 @keyup.enter="commitEdit" @keydown.esc="cancelEdit" @blur="commitEdit"/>
        </p>
      </div>
    </div>
  </main>
</template>


<style scoped>
/* Layout */
.wrapper {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  width: 100%;
  height: 100vh;
}

.wrapper-item {
  width: 320px;
  height: 320px;
  padding: 10px;
  border-left: 1px solid #222;
  border-right: 1px solid #222;
  color: #282828;
  overflow: auto;
}

.hr {
  width: 10%;
}

.gap-medium {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

/* List */
.arrow-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.arrow-list li {
  position: relative;
  padding-left: 1.5em;
  cursor: pointer;
  line-height: 1.6;
  transition: background-color 160ms ease, color 160ms ease;
  user-select: none;
}

.arrow-list li::before {
  content: "➤";
  position: absolute;
  left: 0;
  padding-left: 5px;
  color: #282828;
  transition: color 160ms ease, transform 160ms ease;
}

.arrow-list li:hover {
  text-decoration: underline;
}

.arrow-list li.active {
  background-color: #282828;
  color: #fff;
}

.arrow-list li.active::before {
  color: #fff;
  transform: translateX(1px);
}

/* Detail rows */
.row {
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  gap: 10px;
}

.row::after {
  content: "";
  position: absolute;
  inset: 0;
  background: #282828; /* match your active bg */
  transform: translateX(-101%);
  pointer-events: none;
}

.row.wiping::after {
  animation: wipe-ltr 800ms ease forwards; /* keep in sync with DURATION */
}

@keyframes wipe-ltr {
  0% {
    transform: translateX(-101%);
  }
  50% {
    transform: translateX(0%);
  }
  /* JS swaps content here */
  100% {
    transform: translateX(101%);
  }
}

.row strong {
  min-width: 96px; /* align labels */
  font-weight: 700;
  color: #222;
}

/* Read value */
.value {
  font-weight: 600;
  text-decoration: underline;
  cursor: text;
}

/* Input */
.edit {
  font: inherit;
  padding: 2px 6px;
  border: 1px solid #888;
  border-radius: 4px;
  color: #222;
  background: #fff;
  box-sizing: border-box;
  min-width: 0; /* prevent overflow in flex row */
  max-width: 100%;
}

.edit:focus {
  border-color: #222;
  outline: 2px solid #222;
  outline-offset: 1px;
}

/* Small scrollbar polish (optional) */
.wrapper-item::-webkit-scrollbar {
  width: 8px;
}

.wrapper-item::-webkit-scrollbar-thumb {
  background: #bbb;
  border-radius: 8px;
}

.wrapper-item::-webkit-scrollbar-thumb:hover {
  background: #999;
}
</style>

