# SP2
SP2 status check

## Housekeeping
Settings: sample flow rate (120 vccm), chamber pressure (outdoor pressure as a unit of mb), chamber temperature (sample temperature as unit of °C), and laser power (full power as 5V).

<div style="max-width: 900px;">
  <div style="display: flex; align-items: center; gap: 10px;">
    <button id="prev">◁</button>
    <input type="range" id="slider" min="0" value="0" style="flex: 1; accent-color: #7d63ed;">
    <button id="next">▷</button>
    <strong id="label" style="min-width: 100px; text-align: right;"></strong>
  </div>
  <img id="plot" src="" alt="SP2 config plot" style="width: 100%; margin-top: 10px;">
</div>
<script>
const dates = [
  "20261126", "20261127", "20261128", "20261129", "20261130",
  "20261201", "20261202", "20261203", "20261204", "20261205"
];
const slider = document.getElementById("slider");
const img = document.getElementById("plot");
const label = document.getElementById("label");
slider.max = dates.length - 1;
slider.value = dates.length - 1;
function show(i) {
  i = Math.max(0, Math.min(dates.length - 1, i));
  const d = dates[i];
  slider.value = i;
  img.src = "plots/sp2config/sp2_config_" + d + ".png";
  img.alt = "sp2 " + d;
  label.textContent = d.slice(0,4) + "-" + d.slice(4,6) + "-" + d.slice(6,8);
}
slider.addEventListener("input", () => show(+slider.value));
document.getElementById("prev").onclick = () => show(+slider.value - 1);
document.getElementById("next").onclick = () => show(+slider.value + 1);
show(dates.length - 1);
</script>

<div style="display: flex; align-items: center; gap: 20px;">
  <img src="plots/NSF_Official_logo.png" alt="nsf logo" width="150">
  <p>This research is supported by the National Science Foundation OPP Award 2130203.</p>
</div>