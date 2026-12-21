<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import AppIcon from "./components/AppIcon.vue";
import ProtectionShield from "./components/ProtectionShield.vue";
import content from "./content.js";

const { services, steps, profile } = content;
const menu = ref(false);
const menuButton = ref(null);
const links = [
  ["services", "Услуги"],
  ["about", "О специалисте"],
  ["process", "Этапы работы"],
  ["contacts", "Контакты"],
];
const profileDetails = computed(() =>
  [profile.name, profile.registration, profile.region]
    .filter(Boolean)
    .join(" · "),
);
const contacts = [
  {
    label: "Телефон",
    icon: "phone",
    value: profile.phone,
    href: profile.phone ? "tel:" + profile.phone.replace(/[^+\d]/g, "") : "",
  },
  {
    label: "Электронная почта",
    icon: "mail",
    value: profile.email,
    href: profile.email ? "mailto:" + profile.email : "",
  },
  {
    label: "Telegram",
    icon: "telegram",
    value: profile.telegram ? "@" + profile.telegram.replace(/^@/, "") : "",
    href: profile.telegram
      ? "https://t.me/" + profile.telegram.replace(/^@/, "")
      : "",
  },
];

function closeMenu(event) {
  if (event.key === "Escape" && menu.value) {
    menu.value = false;
    menuButton.value?.focus();
  }
}

let observer;
onMounted(() => {
  window.addEventListener("keydown", closeMenu);
  if (
    window.matchMedia("(prefers-reduced-motion: reduce)").matches ||
    !("IntersectionObserver" in window)
  )
    return;

  observer = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          entry.target.classList.add("visible");
          observer.unobserve(entry.target);
        }
      }
    },
    { threshold: 0.08 },
  );

  document.querySelectorAll(".reveal").forEach((element) => {
    element.classList.add("pending");
    observer.observe(element);
  });
});

onBeforeUnmount(() => {
  observer?.disconnect();
  window.removeEventListener("keydown", closeMenu);
});
</script>
<template>
  <header>
    <a class="skip-link" href="#top">Перейти к содержанию</a>
    <div class="wrap nav">
      <a href="#top" class="brand" @click="menu = false">
        <span class="mark">
          IP
          <span>®</span>
        </span>
        <span>
          Патентный
          <br />
          поверенный
        </span>
      </a>
      <button
        class="menu"
        ref="menuButton"
        type="button"
        aria-controls="main-nav"
        @click="menu = !menu"
        :aria-expanded="menu"
        :aria-label="menu ? 'Закрыть меню' : 'Открыть меню'"
      >
        <AppIcon :name="menu ? 'close' : 'menu'" />
      </button>
      <nav
        id="main-nav"
        aria-label="Основная навигация"
        :class="{ open: menu }"
      >
        <a
          v-for="[id, label] in links"
          :key="id"
          :href="'#' + id"
          @click="menu = false"
        >
          {{ label }}
        </a>
      </nav>
      <a class="btn small" href="#contacts">
        Обсудить задачу
        <AppIcon name="arrow-up-right" />
      </a>
    </div>
  </header>
  <main id="top">
    <section class="hero">
      <div class="wrap hero-grid">
        <div class="hero-copy">
          <div class="tag">
            <i></i>
            Интеллектуальная собственность
          </div>
          <h1>
            Ваши идеи.
            <br />
            Ваши права.
            <br />
            <em>Ваша защита.</em>
          </h1>
          <p>
            Помогаю бизнесу, предпринимателям и авторам защищать
            интеллектуальную собственность — от проверки обозначения до
            регистрации товарного знака и сопровождения патентования.
          </p>
          <div class="actions">
            <a class="btn" href="#contacts">
              Получить консультацию
              <AppIcon name="arrow-up-right" />
            </a>
            <a class="plain" href="#services">
              Изучить услуги
              <AppIcon name="arrow-down" />
            </a>
          </div>
        </div>
        <ProtectionShield />
      </div>
      <div class="wrap hero-foot">
        <span>Товарные знаки</span>
        <span>Изобретения</span>
        <span>Полезные модели</span>
        <span>Промышленные образцы</span>
      </div>
    </section>
    <section id="services" class="section wrap">
      <div class="heading reveal">
        <div>
          <div class="kicker">Направления работы</div>
          <h2>
            Защита на каждом
            <br />
            этапе развития.
          </h2>
        </div>
        <p>
          Подбираю стратегию охраны с учётом вашего продукта, рынка и планов
          развития.
        </p>
      </div>
      <div class="cards">
        <article
          v-for="(item, i) in services"
          :key="item.title"
          class="card reveal"
          :style="{ '--delay': (i % 3) * 80 + 'ms' }"
        >
          <div class="card-top">
            <AppIcon :name="item.icon" />
          </div>
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
          <a class="card-link" href="#contacts">
            Обсудить услугу
            <span class="arrow-circle"><AppIcon name="arrow-right" /></span>
          </a>
        </article>
      </div>
    </section>
    <section id="about" class="about section">
      <div class="wrap about-grid reveal">
        <div class="quote">
          <span>§</span>
          <p>Правовая охрана — не формальность, а актив вашего бизнеса.</p>
        </div>
        <div>
          <div class="kicker">О специалисте</div>
          <h2>
            Экспертный подход.
            <br />
            Личное сопровождение.
          </h2>
          <p v-if="profileDetails" class="profile-details">
            {{ profileDetails }}
          </p>
          <p>
            Помогаю превращать результаты интеллектуального труда в защищённые
            нематериальные активы. Учитываю практическую цель клиента: защитить
            бренд, вывести продукт на рынок, снизить риск конфликта и сохранить
            возможность развития.
          </p>
          <div class="principles">
            <div>
              <b>По существу</b>
              <span>Понятный язык</span>
            </div>
            <div>
              <b>Системно</b>
              <span>Стратегия защиты</span>
            </div>
            <div>
              <b>На связи</b>
              <span>Прозрачный процесс</span>
            </div>
          </div>
        </div>
      </div>
    </section>
    <section id="process" class="section wrap">
      <div class="kicker">Порядок работы</div>
      <h2>От вопроса к решению.</h2>
      <div class="steps">
        <article
          v-for="(step, i) in steps"
          :key="step.title"
          class="reveal"
          :style="{ '--delay': i * 80 + 'ms' }"
        >
          <div class="step-top">
            <span class="step-num">0{{ i + 1 }}</span>
            <AppIcon v-if="i < steps.length - 1" name="arrow-right" />
          </div>
          <h3>{{ step.title }}</h3>
          <p>{{ step.text }}</p>
        </article>
      </div>
    </section>
    <section id="contacts" class="contact section">
      <div class="wrap contact-grid">
        <div class="reveal">
          <div class="kicker">Контакты</div>
          <h2>
            Обсудим
            <br />
            <em>вашу задачу?</em>
          </h2>
          <p>
            Расскажите, что именно хотите защитить. Уточним детали и определим
            дальнейшие шаги.
          </p>
        </div>
        <address class="contact-list reveal">
          <component
            :is="contact.href ? 'a' : 'div'"
            v-for="contact in contacts"
            :key="contact.label"
            :href="contact.href || undefined"
            class="contact-item"
          >
            <span class="contact-icon"><AppIcon :name="contact.icon" /></span>
            <span class="contact-info">
              <span class="contact-label">{{ contact.label }}</span>
              <span class="contact-value">
                {{ contact.value || "Будет указан" }}
              </span>
            </span>
            <AppIcon v-if="contact.href" name="arrow-up-right" />
          </component>
        </address>
      </div>
    </section>
  </main>
  <footer>
    <div class="wrap footer">
      <div class="footer-info">
        <span>
          © {{ new Date().getFullYear() }}
          {{ profile.name || "Патентный поверенный" }}
        </span>
        <span v-if="profile.registration || profile.region">
          {{
            [profile.registration, profile.region].filter(Boolean).join(" · ")
          }}
        </span>
      </div>
      <a class="back-to-top" href="#top">
        Наверх
        <AppIcon name="arrow-up" />
      </a>
    </div>
  </footer>
</template>
