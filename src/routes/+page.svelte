<script lang="ts">
	import BuscadorComp from '$lib/componentes/buscador_comp.svelte';
	import Compuesto from '$lib/componentes/compuesto.svelte';
</script>

<svelte:head>
	<title>Home</title>
	<meta name="description" content="Svelte demo app" />
</svelte:head>

<section>
	<h1>Nombrador de Compuestos <span>Químicos</span> </h1>
	<p>Ingresa una fórmula química y descubre el nombre del compuesto, su tipo y más información relevante.</p>

	<BuscadorComp />

	<Compuesto />
	
</section>

<style>
	section {
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		flex: 0.6;
	}

	h1 {
		width: 100%;
	}

	
</style>
