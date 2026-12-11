# Filter flow

Filter inlet and excess condition. Solid lines denote 1-minute average, grey lines denote raw readings. Flag for data is on.

<div style="max-width: 900px;">
  <div style="display: flex; align-items: center; gap: 10px;">
    <button id="prev">◁</button>
    <input type="range" id="slider" min="0" value="0" style="flex: 1; accent-color: #7d63ed;">
    <button id="next">▷</button>
    <strong id="label" style="min-width: 100px; text-align: right;"></strong>
  </div>
  <img id="plot" src="" alt="flow plot" style="width: 100%; margin-top: 10px;">
</div>
<script>
const dates = [
  "261126", "261127", "261128", "261129", "261130",
  "261201", "261202", "261203", "261204", "261205",
  "261206",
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
  img.src = "plots/flowplots/filter_flow_" + d + ".png";
  img.alt = "flow 20" + d;
  label.textContent = "20" + d.slice(0,2) + "-" + d.slice(2,4) + "-" + d.slice(4,6);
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