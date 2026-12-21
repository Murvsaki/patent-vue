<script setup>
defineProps({
  name: {
    type: String,
    required: true,
  },
});

const paths = {
  phone:
    "M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3.1-8.7A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7l.5 3a2 2 0 0 1-.6 2l-1.3 1.3a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2-.6l3 .5a2 2 0 0 1 2 2.3Z",
  mail: "M3 5h18v14H3z M3 6l9 7 9-7",
  telegram: "m22 3-7 18-4-7-8-4 19-7ZM11 14 22 3",

  "arrow-up-right": "M6 18 18 6 M8 6h10v10",
  "arrow-right": "M4 12h15m-6-6 6 6-6 6",
  "arrow-down": "M12 4v15m-6-6 6 6 6-6",
  "arrow-up": "M12 20V5m-6 6 6-6 6 6",
  menu: "M4 7h16M4 12h16M4 17h16",
  close: "m6 6 12 12M18 6 6 18",
  chevron: "m6 9 6 6 6-6",
  trademark:
    "M12 22a10 10 0 1 0 0-20 10 10 0 0 0 0 20ZM9 17V7h3a3 3 0 0 1 0 6H9m3 0 4 4",
  patent:
    "M9 18h6m-5 4h4M8 15a7 7 0 1 1 8 0c-.7.5-1 1.5-1 3H9c0-1.5-.3-2.5-1-3Z",
  design: "m12 3 9 5-9 5-9-5 9-5ZM3 8v8l9 5 9-5V8m-9 5v8",
  search: "M10.5 18a7.5 7.5 0 1 0 0-15 7.5 7.5 0 0 0 0 15ZM16 16l5 5",
  scales: "M12 3v18M6 21h12M3 7h18M6 7l-4 8h8L6 7Zm12 0-4 8h8l-4-8Z",
  message: "M21 5H3v13h5v4l5-4h8V5ZM7 9h10m-10 5h6",
};
</script>

<template>
  <svg
    class="icon"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="1.65"
    stroke-linecap="round"
    stroke-linejoin="round"
    aria-hidden="true"
    focusable="false"
  >
    <path :d="paths[name]" />
  </svg>
</template>
