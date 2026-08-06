<script>
  import { fly } from 'svelte/transition';
  import { cubicOut } from 'svelte/easing';
  import saweriaLogo from '$lib/asset/saweria-logo.png';
  import trakteerLogo from '$lib/asset/trakteer-logo-new.png';

  let open = false;

  const links = [
    {
      name: 'Saweria',
      url: 'https://saweria.co/ngomonginit',
      img: saweriaLogo,
      color: 'text-orange-600',
    },
    {
      name: 'Trakteer',
      url: 'https://trakteer.id/ricko-tiaka-4pttq/tip',
      img: trakteerLogo,
      color: 'text-red-600',
    },
  ];
</script>

<svelte:window on:keydown={(e) => e.key === 'Escape' && (open = false)} />

<div class="fixed bottom-5 right-5 z-50 flex flex-col items-end gap-3">
  {#if open}
    <div
      class="flex flex-col items-end gap-2.5 p-2.5 bg-white/90 backdrop-blur-sm rounded-3xl shadow-2xl border border-gray-100"
      transition:fly={{ y: 20, duration: 300, easing: cubicOut }}
    >
      {#each links as link}
        <a
          href={link.url}
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center gap-2.5 bg-white text-gray-800 px-3 py-2 rounded-2xl hover:scale-[1.03] hover:bg-gray-50 transition-all duration-300 group"
          on:click={(e) => {
            e.stopPropagation();
            open = false;
          }}
        >
          <span class="w-10 h-10 rounded-xl bg-white flex items-center justify-center border border-gray-100 shadow-md shrink-0 overflow-hidden group-hover:scale-105 transition-transform duration-300">
            <img src={link.img} alt="{link.name} logo" class="w-full h-full object-cover rounded-xl" />
          </span>
          <span class="flex flex-col leading-tight text-left pr-1">
            <span class="text-sm font-bold {link.color}">{link.name}</span>
            <span class="text-[11px] text-gray-400">Buy me a coffee</span>
          </span>
          <i class="fas fa-arrow-right text-xs text-gray-300 group-hover:text-gray-600 group-hover:translate-x-0.5 transition-all duration-300"></i>
        </a>
      {/each}
    </div>
  {/if}

  <button
    type="button"
    class="relative flex items-center gap-2 bg-gradient-to-r from-indigo-600 to-purple-600 hover:from-indigo-700 hover:to-purple-700 pl-4 pr-6 h-14 rounded-full shadow-2xl hover:scale-105 active:scale-95 ring-4 ring-white/60 transition-all duration-300"
    on:click={(e) => {
      e.stopPropagation();
      open = !open;
    }}
    aria-expanded={open}
  >
    <span class="absolute -top-1 -right-1 flex h-4 w-4">
      <span class="absolute inline-flex h-full w-full rounded-full bg-pink-400 opacity-75 animate-ping"></span>
      <span class="relative inline-flex rounded-full h-3.5 w-3.5 bg-pink-500"></span>
    </span>
    <span class="flex h-9 w-9 rounded-full bg-white/20 items-center justify-center mr-1 transition-transform duration-300 {open ? 'rotate-180' : ''}">
      <i class="fas fa-heart text-white text-sm"></i>
    </span>
    <span class="text-sm font-semibold text-white whitespace-nowrap">{open ? 'Close' : 'Support Me'}</span>
    <i class="fas fa-chevron-up text-[10px] text-white/70 ml-1 transition-transform duration-300 {open ? 'rotate-180' : ''}"></i>
  </button>
</div>