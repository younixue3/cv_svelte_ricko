<script lang="ts">
  import { fade, scale } from 'svelte/transition';
  import { onMount, onDestroy } from 'svelte';
  import { browser } from '$app/environment';

  let showModal = false;
  let images: string[] = [];
  let alt = '';
  let currentIndex = 0;

  $: hasMultiple = images.length > 1;
  $: hasPrev = hasMultiple && currentIndex > 0;
  $: hasNext = hasMultiple && currentIndex < images.length - 1;

  export function open(imgList: string[], startIndex = 0, altText = '') {
    images = imgList;
    currentIndex = startIndex;
    alt = altText;
    showModal = true;
    if (browser) document.body.style.overflow = 'hidden';
  }

  export function close() {
    showModal = false;
    if (browser) document.body.style.overflow = 'auto';
  }

  function prev(e: MouseEvent) {
    e.stopPropagation();
    if (hasPrev) currentIndex--;
  }

  function next(e: MouseEvent) {
    e.stopPropagation();
    if (hasNext) currentIndex++;
  }

  function goTo(index: number) {
    currentIndex = index;
  }

  function onKeydown(e: KeyboardEvent) {
    if (!showModal) return;
    if (e.key === 'Escape') close();
    if (e.key === 'ArrowLeft' && hasPrev) currentIndex--;
    if (e.key === 'ArrowRight' && hasNext) currentIndex++;
  }

  function onBackdropClick(e: MouseEvent) {
    if (e.target === e.currentTarget) close();
  }

  onMount(() => {
    if (browser) window.addEventListener('keydown', onKeydown);
  });

  onDestroy(() => {
    if (browser) {
      window.removeEventListener('keydown', onKeydown);
      document.body.style.overflow = 'auto';
    }
  });
</script>

{#if showModal}
  <div
    transition:fade={{ duration: 200 }}
    class="fixed inset-0 bg-black/90 z-[1000] flex flex-col items-center justify-center p-4"
    on:click={onBackdropClick}
    on:keydown={(e) => {if (e.key === 'Escape') close();}}
    role="dialog"
    aria-modal="true"
    aria-label="Image gallery"
  >
    <button
      class="absolute top-4 right-4 sm:top-6 sm:right-6 text-white/80 hover:text-white text-4xl leading-none w-10 h-10 flex items-center justify-center rounded-full bg-black/30 hover:bg-black/50 transition-all z-20"
      on:click={close}
      type="button"
      aria-label="Close gallery"
    >&times;</button>

    <div class="relative flex items-center justify-center w-full max-w-6xl flex-1 min-h-0">
      {#if hasPrev}
        <button
          class="absolute left-2 sm:left-4 text-white/80 hover:text-white text-5xl sm:text-6xl leading-none w-12 h-12 sm:w-16 sm:h-16 flex items-center justify-center rounded-full bg-black/30 hover:bg-black/50 transition-all z-10"
          on:click={prev}
          type="button"
          aria-label="Previous image"
        >&#8249;</button>
      {/if}

      <img
        src={images[currentIndex]}
        alt={alt}
        class="max-w-full max-h-[60vh] sm:max-h-[70vh] object-contain rounded-lg select-none"
        in:scale={{ duration: 250, start: 0.95 }}
        draggable={false}
      />

      {#if hasNext}
        <button
          class="absolute right-2 sm:right-4 text-white/80 hover:text-white text-5xl sm:text-6xl leading-none w-12 h-12 sm:w-16 sm:h-16 flex items-center justify-center rounded-full bg-black/30 hover:bg-black/50 transition-all z-10"
          on:click={next}
          type="button"
          aria-label="Next image"
        >&#8250;</button>
      {/if}
    </div>

    {#if hasMultiple}
      <p class="text-white/60 text-sm mt-3 font-medium">
        {currentIndex + 1} / {images.length}
      </p>
    {/if}

    {#if hasMultiple}
      <div class="flex gap-2 mt-4 pb-2 overflow-x-auto max-w-full px-4 gallery-thumbnails">
        {#each images as img, i}
          <button
            on:click={() => goTo(i)}
            class="shrink-0 w-14 h-10 sm:w-20 sm:h-14 rounded-lg overflow-hidden border-2 transition-all duration-200 {i === currentIndex ? 'border-white opacity-100 scale-105' : 'border-transparent opacity-50 hover:opacity-80'}"
            type="button"
            aria-label="Go to image {i + 1}"
          >
            <img src={img} alt="" class="w-full h-full object-cover pointer-events-none" draggable={false} />
          </button>
        {/each}
      </div>
    {/if}
  </div>
{/if}

<style>
  .gallery-thumbnails::-webkit-scrollbar {
    height: 4px;
  }
  .gallery-thumbnails::-webkit-scrollbar-track {
    background: transparent;
  }
  .gallery-thumbnails::-webkit-scrollbar-thumb {
    background: rgba(255, 255, 255, 0.3);
    border-radius: 2px;
  }
</style>
