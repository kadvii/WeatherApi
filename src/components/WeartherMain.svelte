<script>
  import API from "./API.svelte";

  let inputCity = "";
  let city = "";

  function WeatherButton() {
    city = inputCity.trim();
  }
</script>

<main class="min-h-screen flex items-center justify-center bg-slate-900 text-slate-100">
  <div class="w-full max-w-md bg-slate-800/80 border border-slate-700 rounded-2xl shadow-xl p-6 space-y-5">

    <h1 class="text-2xl font-semibold text-center">
      Simple Weather App 🌤️
    </h1>

    <p class="text-sm text-slate-300 text-center">
      Type a city name and click <span class="font-semibold">Get Weather</span>.
    </p>

    <div class="flex gap-2">
      <input
        type="text"
        placeholder="Enter city name"
        bind:value={inputCity}
        class="flex-1 rounded-xl border border-slate-600 bg-slate-900/70 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500"
      />

      <button
        on:click={WeatherButton}
        class="rounded-xl bg-sky-500 hover:bg-sky-400 active:bg-sky-600 text-white px-4 py-2 text-sm font-medium transition"
      >
        Get Weather
      </button>
    </div>

    <API city={city} />
  </div>
</main>
