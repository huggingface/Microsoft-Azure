<script>
  import { page } from '$app/state';

  let { children } = $props();
  let guide = $state();

  $effect(() => {
    if (!guide) return;
    const url = page.url;
    const cards = [...guide.querySelectorAll('nav a[aria-controls]')];
    const harness = url.searchParams.get('harness') ?? url.hash.slice(1);
    const selected = cards.find(card => new URL(card.href).searchParams.get('harness') === harness) ?? cards[0];

    for (const card of cards) {
      const active = card === selected;
      guide.querySelector('#' + card.getAttribute('aria-controls')).hidden = !active;
      card.setAttribute('aria-current', String(active));
    }
  });
</script>

<svelte:head>
  <style>
    #harness-guide nav a[aria-current="true"] {
      outline: 2px solid currentColor;
      outline-offset: 2px;
    }
  </style>
</svelte:head>

<div id="harness-guide" bind:this={guide}>
  {@render children()}
</div>
