<script>let {data}=$props();</script>
<svelte:head><title>Workshop calendar</title></svelte:head>
<main><h1>Workshops</h1><ul>{#each data.events as event}<li>{event}</li>{/each}</ul></main>
