

# Подключение сборщика Vite к проекту





<div id="57d7d4f0-d25c-4d82-9164-cd8dda153ac7" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">



Вы уже знаете, что такое сборка и какие существуют основные сборщики кода. В этом уроке разберёмся, как подключить к проекту один из таких инструментов сборки — Vite.





Для работы Vite требуется установленная в системе версия Node.js выше 20.19. Вы можете узнать версию Node.js открыв терминал и введя команду `node -v`. Если ваша версия ниже, обновите её до актуальной, следуя инструкции [на официальном сайте](https://nodejs.org/en/download).







<div class="content-expander content-expander_expanded theory-viewer__block theory-viewer__block_type_action-button">

С версией Node.js всё в порядке



<div id="aea4d25e-4955-4bce-b2c3-7e40d511e26c" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

## Создание шаблона проекта с Vite



Если вы начинаете проект с нуля, удобнее всего воспользоваться готовым шаблоном с уже подключенным сборщиком Vite.





Для создания такого шаблона нужно ввести в терминал команду `npm create vite@latest <project-name>`. Затем в терминале появится запрос на выбор фреймворка — среди доступных вариантов будут React, Vue и другие популярные решения.



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
◆  Select a framework:
│  ● Vanilla
│  ○ Vue
│  ○ React
│  ○ Preact
│  ○ Lit
│  ○ Svelte
│  ○ Solid
│  ○ Qwik
│  ○ Angular
│  ○ Others 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 273px; --scrollbar-control-size: 273px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















После выбора фреймворка терминал предложит указать, на каком языке вы планируете писать проект — на JavaScript или TypeScript:



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
◆  Select a variant:
│  ○ TypeScript
│  ● JavaScript 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 81px; --scrollbar-control-size: 81px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















После завершения интерактивной конфигурации проекта терминал подскажет действия, которые нужно совершить для запуска созданного проекта. Первая команда — это установка зависимостей, вторая — запуск dev-сервера.



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
Done. Now run:

  npm install
  npm run dev 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 105px; --scrollbar-control-size: 105px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















После установки зависимостей и запуска dev-сервера вы увидите в консоли:



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
VITE v6.2.2  ready in 262 ms

  ➜  Local:   http://localhost:5173/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 129px; --scrollbar-control-size: 129px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Перейдя в браузере по адресу <http://localhost:5173/> вы увидите, что открылся приветственный интерфейс:





<div class="downloadable-image">

![](img/6672487ab634cf76305215215e4b1332b276b6bd.png "aspect=1")





## Подключение Vite к существующему проекту



Если проект уже инициализирован (то есть в корне присутствует файл `package.json`), достаточно открыть терминал и выполнить команду:



<div class="bash code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код

BASH



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
npm install vite --save-dev 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 36px; --scrollbar-control-size: 36px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Если же нет — сначала выполните команду `npm init -y`, а затем установите Vite как зависимость для разработки.





После этого добавьте в файл `package.json` в раздел `scripts` команды для запуска и сборки проекта:



<div class="javascript code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код

JAVASCRIPT



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
"scripts": {
  "dev": "vite",
  "build": "vite build"
} 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 105px; --scrollbar-control-size: 105px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Теперь можно запускать dev-сервер командой `npm run dev` и собирать проект командой `npm run build`.





В следующем уроке разберёмся, как подключать ресурсы в проекте с Vite и конфигурировать сборку.








[Продолжить...](readme6.md)