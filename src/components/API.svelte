<script>
  export let city = "";

  let temperature = null;
  let loading = false;
  let error = "";

  $: if (city) {
    fetchWeather(city);
  }

  async function fetchWeather(cityName) {
    try {
      loading = true;
      error = "";
      temperature = null;

      const geo = await fetch(
        `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(cityName)}`
      );
      const geoData = await geo.json();

      if (!geoData.results || geoData.results.length === 0) {
        error = "City not found!";
        loading = false;
        return;
      }

      const lat = geoData.results[0].latitude;
      const lon = geoData.results[0].longitude;

      const weather = await fetch(
        `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m`
      );
      const weatherData = await weather.json();

      temperature = weatherData.current.temperature_2m;
    } catch (e) {
      error = "Error while fetching weather.";
      console.error(e);
    } finally {
      loading = false;
    }
  }
</script>

{#if !city}
  <p>Enter a city and click "Get Weather".</p>
{:else if loading}
  <p>Loading weather for {city}...</p>
{:else if error}
  <p>{error}</p>
{:else if temperature !== null}
  <p>Temperature in {city}: {temperature}°C</p>
{/if}
