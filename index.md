---
layout: default
title: "kremenCSS"
---

<button>Кнопка 1</button>
<button class="recommend" onclick="document.getElementById('toastmessage').classList.toggle('hidden');">Кнопка 2</button>
<button class="danger">Кнопка 3</button>

<button accentColor>Кнопка 7</button>

<input type="text" />
<input type="password" />

<textarea></textarea>

<div class="rightpanel" style="z-index: 790;">
    <h1 class="heading">Панель.</h1>

    <button class="danger">Кнопка 4</button>
    <button class="recommend">Кнопка 5</button>
    <button>Кнопка 6</button>

    <input type="text" />
</div>

<div class="toast hidden" id="toastmessage">
    <span>Це тостове повідомлення.</span>
</div>