<script lang="ts">
  let value = "";
  const placeholder = "Ingresa una fórmula química (ej: H2O, NaCl, H2SO4)";
  const ejemplos = ["H2O", "NaCl", "H2SO4", "NaOH", "CO2", "CH4"];

  function setEjemplo(ej: string) {
    value = ej;
  }
</script>

<div class="main-container">
  <!-- Contenedor principal del input -->
  <div class="search-wrapper">
    <div class="icon-box">
      <i class="bi bi-atom"></i>
    </div>

    <div class="input-relative">
      <span class="ghost-measure">{value || placeholder}</span>
      <input 
        type="text" 
        bind:value 
        {placeholder} 
        spellcheck="false"
      />
    </div>

    <button class="btn-buscar">
      <i class="bi bi-search"></i>
      <span>Buscar</span>
    </button>
  </div>


  <div class="examples-row">
    <span>Ejemplos:</span>
    {#each ejemplos as ej}
      <button class="badge-ejemplo" on:click={() => setEjemplo(ej)}>
        {ej}
      </button>
    {/each}
  </div>
</div>

<style>
  :global(body) {
    background-color: #050a0e; /* Fondo oscuro profundo */
    color: #e0e0e0;
    font-family: 'Inter', sans-serif;
  }

  .main-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1.5rem;
    padding: 2rem;
  }

  .search-wrapper {
    display: flex;
    align-items: center;
    background: #0b141a; /* Fondo del input */
    border: 1px solid #1a2c38;
    border-radius: 18px;
    padding: 8px 12px;
    box-shadow: 0 0 20px rgba(0, 255, 170, 0.05); /* Brillo sutil */
    width: 100%;
    max-width: 800px;
    transition: border-color 0.3s;
  }

  .search-wrapper:focus-within {
    border-color: #008f68;
    box-shadow: 0 0 15px rgba(0, 255, 170, 0.1);
  }

  .icon-box {
    background: #0d1f21;
    color: #00ffa2;
    padding: 12px;
    border-radius: 12px;
    font-size: 1.5rem;
    margin-right: 15px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .input-relative {
    display: inline-grid;
    flex-grow: 1;
    align-items: center;
    margin-right: 10px;
  }

  .ghost-measure, input {
    grid-area: 1 / 1;
    font-size: 1.1rem;
    padding: 8px 0;
    border: none;
    outline: none;
    font-family: inherit;
  }

  .ghost-measure {
    visibility: hidden;
    white-space: pre;
    pointer-events: none;
    min-width: 300px; /* Ancho mínimo para el placeholder */
  }

  input {
    background: transparent;
    color: #fff;
    width: 100%;
  }

  input::placeholder {
    color: #556a75;
  }

  .btn-buscar {
    background: #006d54;
    color: #050a0e;
    border: none;
    padding: 12px 25px;
    border-radius: 14px;
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    transition: background 0.2s;
  }

  .btn-buscar:hover {
    background: #008f68;
  }

  /* Estilos de los ejemplos */
  .examples-row {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.9rem;
    color: #7a8c96;
  }

  .badge-ejemplo {
    background: #1a242d;
    color: #fff;
    border: none;
    padding: 6px 14px;
    border-radius: 10px;
    cursor: pointer;
    transition: background 0.2s;
  }

  .badge-ejemplo:hover {
    background: #2a3844;
    color: #00ffa2;
  }
</style>