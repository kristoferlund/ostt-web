<script setup lang="ts">
// The home page's pointers to the two dictation plugins.
const plugins = [
  { id: 'macos', name: 'macOS', text: 'A menu bar app. Hold Right Option and speak into any app.', more: 'Download for macOS' },
  { id: 'omarchy', name: 'Omarchy', text: 'Behind Omarchy’s own dictation keys, with a bar widget.', more: 'Add the plugin' }
] as const
</script>

<template>
  <div class="presentation directory">
    <h2 class="mask">Dictate from your desktop.</h2>
    <p class="intro mask">The same OSTT models, one key away from the app you’re writing in.</p>
    <div class="destinations">
      <a v-for="p in plugins" :key="p.id" :href="`/${p.id}`" class="destination mask">
        <span class="platform-mark" :class="`${p.id}-mark`" role="img" :aria-label="`OSTT Dictation for ${p.name}`"></span>
        <p>{{ p.text }}</p>
        <span class="more">{{ p.more }} <span aria-hidden="true">→</span></span>
      </a>
    </div>
  </div>
</template>

<style scoped>
.presentation {
  color: var(--ink);
  margin-inline: auto;
  --sig: var(--platform-accent, #a5b4ff);
}
html:not(.dark) .presentation { --platform-accent: #47578d; }

/* Home: two quiet, centered cards. */
.directory { max-width: 760px; padding: 24px 20px; }
.directory h2 { margin: 0; text-align: center; font-size: clamp(1.6rem, 4vw, 2.4rem); letter-spacing: -.04em; font-weight: 600; }
.intro { text-align: center; color: var(--body); margin: 10px auto 36px; text-wrap: balance; }
.destinations {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
  gap: 20px;
}
.destination {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 28px 30px;
  border: 1px solid var(--color-hairline);
  border-radius: 12px;
  color: inherit;
  text-align: center;
  text-decoration: none;
  transition: border-color .15s ease, background-color .15s ease;
}
.destination .platform-mark {
  width: 150px;
  height: 36px;
  mask-position: center;
}
.destination .macos-mark { width: 118px; }
.destination p {
  margin: 22px 0 0;
  max-width: 26ch;
  color: var(--body);
  font-size: .95rem;
  line-height: 1.5;
  text-wrap: balance;
}
.more {
  margin-top: 18px;
  color: var(--sig);
  font: 500 12px/1 var(--font-code);
  letter-spacing: .06em;
  text-transform: uppercase;
}
.destination:hover { border-color: var(--mute, var(--body)); }
.destination:hover .more { text-decoration: underline; text-underline-offset: 4px; }
.destination:focus-visible { outline: 2px solid var(--sig); outline-offset: 4px; }

</style>
