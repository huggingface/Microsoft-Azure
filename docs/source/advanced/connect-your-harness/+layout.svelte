<script>
  let { children } = $props();
</script>

<!-- Keep the fragment selectors in the rendered page head, including on first load. -->
<svelte:head>
  <style>
    .harness-picker { position: relative; }
    .harness-choice { position: absolute; top: 0; scroll-margin-top: 6rem; }
    .harness-guide { display: none; }
    /* The unqualified URL opens Codex. Fragment links also work with Back and Forward. */
    .harness-picker:not(:has(.harness-choice:target)) #codex-instructions,
    #codex:target ~ #codex-instructions,
    #hermes-agent:target ~ #hermes-agent-instructions,
    #claude-code:target ~ #claude-code-instructions,
    #opencode:target ~ #opencode-instructions,
    #pi:target ~ #pi-instructions {
      display: block;
    }
    .harness-picker:not(:has(.harness-choice:target)) a[href="#codex"],
    #codex:target ~ nav a[href="#codex"],
    #hermes-agent:target ~ nav a[href="#hermes-agent"],
    #claude-code:target ~ nav a[href="#claude-code"],
    #opencode:target ~ nav a[href="#opencode"],
    #pi:target ~ nav a[href="#pi"] {
      outline: 2px solid currentColor;
      outline-offset: 2px;
    }
  </style>
</svelte:head>

{@render children()}
