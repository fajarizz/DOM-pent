<script setup>
import data from "@/data.js";
import {computed, ref} from "vue";

const selectedId = ref(null);
const isWiping = ref(false);
// One source of truth for timing
const DURATION = 800; // ms, pick a number and stick to it
const isTransitioning = ref(false);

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
    data.find(item => item.id === selectedId.value)
);
</script>

<template>
  <main class="wrapper" style="--dur: 800ms;">
    <div class="wrapper-item">
      <ul class="arrow-list" id="arrow-list">
        <li
            v-for="item in data"
            :key="item.id"
            :class="{ active: selectedId === item.id }"
            :id="item.id"
            @click="handleClick(item.id)"
        >
          {{ item.name }}
        </li>
      </ul>
    </div>

    <hr class="hr"/>

    <div class="wrapper-item content-box">
      <div class="content-inner">
        <div v-if="selectedItem">
          <h3 class="wipe-line" :class="{ wiping: isWiping }">
            Name: <span>{{ selectedItem.name }}</span>
          </h3>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            Street: <span>{{ selectedItem.street }}</span>
          </p>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            City: <span>{{ selectedItem.city }}</span>
          </p>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            State: <span>{{ selectedItem.state }}</span>
          </p>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            Country: <span>{{ selectedItem.country }}</span>
          </p>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            Telephone: <span>{{ selectedItem.telephone }}</span>
          </p>
          <p class="wipe-line" :class="{ wiping: isWiping }">
            Birthday: <span>{{ selectedItem.birthdate }}</span>
          </p>
        </div>
        <div v-else>
          <em>Click an item to reveal details</em>
        </div>
      </div>
    </div>
  </main>
</template>

<style scoped>
.wrapper {
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
  width: 100%;
  height: 100vh;
  gap: 10px;
}

.wrapper-item {
  width: 300px;
  height: 300px;
  padding: 10px;
  border-left: 1px solid #222;
  border-right: 1px solid #222;
  color: #282828;
}

.hr {
  width: 10%;
}

.arrow-list {
  list-style: none;
  padding: 0;
}

.arrow-list li {
  position: relative;
  padding-left: 1.5em;
  cursor: pointer;
}

.arrow-list li::before {
  content: "➤";
  position: absolute;
  left: 0;
  color: #282828;
  padding-left: 5px;
}

.arrow-list li.active {
  background: #282828;
  color: #fff;
}

.arrow-list li.active::before {
  color: #fff;
}

/* Per-line wipe */
.wipe-line {
  position: relative;
  overflow: hidden;
  margin: 0 0 6px 0;
}

.wipe-line::after {
  content: "";
  position: absolute;
  inset: 0;
  background: #282828;
  transform: translateX(-101%);
  pointer-events: none;
}

.wipe-line.wiping::after {
  animation: wipe-ltr var(--dur) ease-in-out forwards;
}

@keyframes wipe-ltr {
  0% {
    transform: translateX(-101%);
  }
  50% {
    transform: translateX(0%);
  }
  100% {
    transform: translateX(101%);
  }
}

.content-box {
  position: relative;
  overflow: hidden;
}

span {
  font-weight: bold;
  text-decoration: underline;
}
</style>
