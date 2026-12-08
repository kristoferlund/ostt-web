<script setup lang="ts">
// The hero lockup on the platform pages: OSTT's own mark, small, joined by a
// short line to the platform's wordmark, large.
defineProps<{ platform: 'macos' | 'omarchy' }>()
</script>

<template>
  <div class="lockup" :class="platform" role="img" :aria-label="`OSTT for ${platform === 'macos' ? 'macOS' : 'Omarchy'}`">
    <span class="ostt-mark"></span>
    <i class="link"></i>
    <span class="platform-mark" :class="`${platform}-mark`"></span>
  </div>
</template>

<style scoped>
.lockup {
  --sig: var(--platform-accent, #a5b4ff);
  display: flex;
  flex-direction: column;
  align-items: center;
  color: var(--ink);
}
html:not(.dark) .lockup { --platform-accent: #47578d; }
.ostt-mark {
  display: block;
  width: 46px;
  height: 34px;
  background: currentColor;
  mask: url('/logo.svg') center / contain no-repeat;
  -webkit-mask: url('/logo.svg') center / contain no-repeat;
}
.link {
  display: block;
  width: 1px;
  height: 34px;
  margin-top: 16px;
  background: linear-gradient(var(--color-hairline), var(--sig));
}
.platform-mark {
  width: min(78vw, 360px);
  height: auto;
  aspect-ratio: 1215 / 285;
  margin-top: 18px;
  mask-position: center;
}
.macos .platform-mark { width: min(68vw, 300px); aspect-ratio: 4 / 1; }
</style>
