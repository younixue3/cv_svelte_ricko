<script>
  import '../app.css';
  import HeaderComponent from "./Component/HeaderComponent.svelte";
  import FooterComponent from "./Component/FooterComponent.svelte";
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';

  onMount(async () => {
    if (!browser) return;
    const { gsap } = await import('gsap');
    const { ScrollTrigger } = await import('gsap/ScrollTrigger');
    gsap.registerPlugin(ScrollTrigger);
    ScrollTrigger.config({ ignoreMobileResize: true, limitCallbacks: true });
  });
</script>

<div class="flex flex-col min-h-screen">
  <HeaderComponent />
  <main class="flex-1 pt-16">
    <slot />
  </main>
  <FooterComponent />
</div>
