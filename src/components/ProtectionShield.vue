<template>
  <div class="hero-art" aria-hidden="true">
    <div class="art-label">ИНТЕЛЛЕКТУАЛЬНАЯ СОБСТВЕННОСТЬ</div>
    <svg viewBox="0 0 480 430" fill="none">
      <defs>
        <linearGradient
          id="shield-edge"
          x1="140"
          y1="100"
          x2="340"
          y2="340"
          gradientUnits="userSpaceOnUse"
        >
          <stop stop-color="#fff9e9" />
          <stop offset=".35" stop-color="#a7d6ba" />
          <stop offset=".7" stop-color="#4d856b" />
          <stop offset="1" stop-color="#d5efdc" />
        </linearGradient>
        <linearGradient
          id="shield-face"
          x1="152"
          y1="90"
          x2="328"
          y2="335"
          gradientUnits="userSpaceOnUse"
        >
          <stop stop-color="#a9d8bd" />
          <stop offset=".45" stop-color="#528e73" />
          <stop offset="1" stop-color="#214e40" />
        </linearGradient>
        <linearGradient
          id="shield-highlight"
          x1="160"
          y1="120"
          x2="270"
          y2="300"
          gradientUnits="userSpaceOnUse"
        >
          <stop stop-color="#f7f5df" stop-opacity=".48" />
          <stop offset="1" stop-color="#c9ead4" stop-opacity="0" />
        </linearGradient>
        <linearGradient
          id="shield-check"
          x1="205"
          y1="180"
          x2="280"
          y2="250"
          gradientUnits="userSpaceOnUse"
        >
          <stop stop-color="#fffaf0" />
          <stop offset="1" stop-color="#d2edc9" />
        </linearGradient>
        <radialGradient id="shield-halo">
          <stop stop-color="#fffdf3" stop-opacity=".9" />
          <stop offset="1" stop-color="#fffdf3" stop-opacity="0" />
        </radialGradient>
      </defs>

      <circle cx="240" cy="210" r="180" fill="url(#shield-halo)" />
      <g stroke="currentColor" stroke-width=".8" opacity=".65">
        <circle cx="240" cy="210" r="180" />
        <path
          d="M60 210h360M240 30v360M112 82l256 256M112 338 368 82"
          opacity=".35"
        />
      </g>
      <g class="shield-orbit" stroke="#77a991" stroke-width="1">
        <circle cx="240" cy="210" r="145" stroke-dasharray="3 8" />
        <ellipse
          cx="240"
          cy="210"
          rx="85"
          ry="180"
          transform="rotate(45 240 210)"
          opacity=".7"
        />
        <circle
          cx="112.7"
          cy="337.3"
          r="4"
          fill="#438267"
          stroke="#e9f5e9"
          stroke-width="2"
        />
      </g>
      <g class="shield-orbit shield-orbit-reverse">
        <ellipse
          cx="240"
          cy="210"
          rx="85"
          ry="180"
          transform="rotate(-45 240 210)"
          stroke="#77a991"
          stroke-width=".8"
          opacity=".65"
        />
        <circle
          cx="367.3"
          cy="337.3"
          r="5"
          fill="#f3ebd7"
          stroke="#60967d"
          stroke-width="1.5"
        />
      </g>

      <g class="shield">
        <path
          d="M240 94 334 136v79c0 65-48 109-94 133-46-24-94-68-94-133v-79Z"
          fill="#315e50"
          stroke="#315e50"
          stroke-width="2"
        />
        <path
          d="M240 89 334 131v79c0 65-48 109-94 133-46-24-94-68-94-133v-79Z"
          fill="url(#shield-edge)"
        />
        <path
          d="M240 102 322 139v71c0 58-43 97-82 119-39-22-82-61-82-119v-71Z"
          fill="url(#shield-face)"
          stroke="#e5f2d9"
          stroke-opacity=".8"
          stroke-width="1.2"
        />
        <path
          d="M240 102 158 139v71c0 58 43 97 82 119Z"
          fill="url(#shield-highlight)"
        />
        <path
          d="M240 117 308 148v62c0 49-36 85-68 104-32-19-68-55-68-104v-62Z"
          stroke="#d6eddb"
          stroke-opacity=".42"
        />
        <circle
          cx="240"
          cy="211"
          r="45"
          fill="#245746"
          fill-opacity=".26"
          stroke="#d3ead5"
          stroke-opacity=".5"
        />
        <path
          class="shield-check"
          d="m216 211 17 18 34-38"
          pathLength="1"
          stroke="url(#shield-check)"
          stroke-width="7"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
        <path
          d="M163 145v58M174 135l66-30"
          stroke="#fff9e9"
          stroke-opacity=".7"
          stroke-width="1.5"
          stroke-linecap="round"
        />
      </g>
    </svg>
    <div class="art-label bottom">ПРАВОВАЯ ОХРАНА</div>
  </div>
</template>
