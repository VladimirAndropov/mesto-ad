

# Как подключать ресурсы в проекте с Vite и конфигурировать сборку








В прошлом уроке вы научились создавать шаблон проекта с Vite и подключать его к уже существующему проекту. А в этом разберём:



  - Как подключать ресурсы в проекте с Vite (CSS, изображения, шрифты);
  - Как конфигурировать сборку;
  - Как использовать готовые плагины для расширения возможностей Vite;
  - Где искать дополнительные настройки Vite.

## Подключение ресурсов в проекте с Vite



Существует несколько способов подключения CSS, изображений и шрифтов в проектах. Давайте их рассмотрим.





**Подключение CSS.**





Простейший способ подключить файл стилей — импортировать его прямо в JavaScript:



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
import './style.css'; 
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















После сборки этот импорт будет заменён на JavaScript код, который при исполнении добавит тег `<link>` со ссылкой или тег `<style>` с кодом стилей в `<head>` область страницы. Такие включения могут быть дополнительно объединены и сжаты, а способ их подключения определяется правилами оптимизации и настройками сборщика.





**Подключение изображений и шрифтов.**





Все файлы, размещённые в папке `public`, доступны по корневому пути `/`. Например, подключить изображение, можно так:



<div class="markup code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код

MARKUP



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
<img src="/logo.png" alt="Логотип"> 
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















Альтернативный способ — импортировать изображения напрямую в JavaScript:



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
import logo from './logo.png';

const img = document.createElement('img');
img.src = logo;
document.body.appendChild(img); 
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















В этом случае сборщик автоматически подставит правильный путь к файлу. Если изображение небольшое (по умолчанию — менее 4 KB), его содержимое будет встроено прямо в код в формате Base64. Это избавит от необходимости выполнять отдельный запрос к серверу для загрузки изображения.



## Конфигурирование сборки



По мере роста проекта появится необходимость в дополнительных настройках сборщика — для этого у Vite существует конфигурационный файл `vite.config.js`. В нём можно настроить как будет происходить сборка проекта, dev-сервер и подключить плагины.





Базовый конфиг выглядит так:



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
import { defineConfig } from 'vite';
import { resolve } from 'path';

export default defineConfig({
  root: '.', // корень проекта
  build: {
    outDir: 'dist',     // папка для сборки
    emptyOutDir: true,  // очистка dist перед сборкой
    rollupOptions: {
      input: resolve(__dirname, 'index.html'), // точка входа — index.html
    },
  },
  server: {
    open: true,     // автоматически открывать страницу в браузере
    port: 3000,     // порт dev-сервера
  },
}); 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 417px; --scrollbar-control-size: 417px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Для сборки production-бандла у Vite есть специальная секция`build.rollupOptions`. Она позволяет настраивать Rollup использующийся под капотом Vite. В документации Vite даже есть ссылки на [документацию](https://rollupjs.org/configuration-options/) настроек Rollup.





Рассмотрим три техники, которые помогут оптимизировать исходный код.





**Tree shaking.**





Vite поддерживает **tree shaking** — процесс удаления неиспользуемого кода, что позволяет значительно сократить размер итогового бандла. В результате в финальный файл попадает только тот JavaScript, который действительно используется в приложении.





Пример настройки:



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
export default defineConfig({
  build: {
    minify: 'terser', // Минифицируем код для уменьшения размера бандла
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules')) {
            return 'vendor'; // Вынесем зависимости в отдельный файл
          }
        }
      }
    }
  }
}); 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 345px; --scrollbar-control-size: 345px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">













  - `minify: 'terser'` — включает минификацию с помощью `terser`, который делает код компактнее;
  - `manualChunks` — позволяет разделять код на несколько файлов, чтобы браузер загружал только нужные части;
  - `vendor` — для ускорения загрузки все файлы из `node_modules` будут вынесены в отдельный файл `vendor.js`.



**Кастомизация сборки.**





Иногда в одном проекте нужно собирать несколько HTML-страниц — например, если у вас есть главная страница и панель администратора. Vite позволяет это сделать с помощью Rollup.



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'), // Главная страница
        admin: resolve(__dirname, 'admin.html') // Страница администратора
      }
    }
  }
}); 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 249px; --scrollbar-control-size: 249px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















После сборки у вас будет две отдельные страницы: `dist/index.html` и `dist/admin.html`.





**Дополнительные настройки сборки.**





Vite позволяет управлять тем, как код будет обрабатываться и оптимизироваться:



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
export default defineConfig({
  build: {
    target: 'esnext', // Указываем, на какую версию JS ориентироваться
    sourcemap: true, // Включаем карты кода для отладки
    minify: 'terser',
    cssCodeSplit: true // Разделяем CSS на отдельные файлы
  }
}); 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 201px; --scrollbar-control-size: 201px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">













  - `target: 'esnext'` — код будет использовать самые современные возможности JavaScript;
  - `sourcemap: true` — создаёт файлы `.map`, которые помогают делать отладку кода в браузере. Если в коде случится ошибка, без этих файлов вам придётся разбираться в devtools с преобразованным или даже сжатым кодом (а это, мягко говоря, неудобно). А sourcemap позволит видеть строчку с ошибкой так, как будто код не менялся. Это определённо облегчает и ускоряет отладку;
  - `minify` — указывает, какой минификатор использовать. По умолчанию это `esbuild`: он очень быстрый, и многие переходят на него. Но можно выбрать `terser`: де-факто `terser` является промышленным стандартом сжатия. Он работает в десять раз медленнее `esbuild`, но выдаёт лучший результат;
  - `cssCodeSplit: true` — позволяет разделять CSS по разным файлам, а не объединять всё в один большой файл.

## Как использовать готовые плагины в Vite



Плагины в Vite добавляют новые возможности: помогают работать с нестандартными форматами файлов, изменять процесс компиляции и добавлять поддержку новых технологий.





В Vite плагины подключаются в конфигурационном файле сборщика в параметре `plugins`:



<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
import { defineConfig } from 'vite';
import somePlugin from 'vite-plugin-example';

export default defineConfig({
  plugins: [plugin-name()]
}); 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 153px; --scrollbar-control-size: 153px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_horizontal" size="1" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 688px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Вот плагины, которые могут вам пригодиться при разработке:



  - 
    
    
    
    **[vite-plugin-image-optimizer](https://www.npmjs.com/package/vite-plugin-image-optimizer)** — оптимизирует изображения при сборке, уменьшая их размер:
    
    
    
    <div class="code-block code-block_theme_light">
    
    <div class="code-block__tools">
    
    Скопировать код
    
    
    
    <div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">
    
    <div>
    
    
    
    <div class="scrollable__content-wrapper">
    
    <div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">
    
    <div class="scrollable__content">
    
    ``` code-block__code-wrapper
    import { ViteImageOptimizer } from 'vite-plugin-image-optimizer';
      
    export default defineConfig({
      plugins: [
        ViteImageOptimizer({ test: /\.(jpe?g|png|gif|tiff|webp|svg|avif)$/i, png: { quality: 80 }, jpeg: { quality: 75 }, webp: { lossless: true }     })
      ]
    }); 
    ```
    
    <div>
    
    
    
    
    
    
    
    
    
    <div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_hidden scrollable__scrollbar scrollable__scrollbar_type_vertical" size="1" style="--scrollbar-offset-size: 177px; --scrollbar-control-size: 177px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">
    
    <div class="scrollbar__control-container">
    
    <div class="scrollbar__control">
    
    <div class="scrollbar__control-line">
    
    
    
    
    
    
    
    
    
    <div class="section scrollbar-default scrollbar scrollbar_horizontal scrollable__scrollbar scrollable__scrollbar_type_horizontal" style="--scrollbar-offset-size: 640px; --scrollbar-control-size: 359.6293176074136px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">
    
    <div class="scrollbar__control-container">
    
    <div class="scrollbar__control">
    
    <div class="scrollbar__control-line">
    
    
    
    
    
    
    
    
    
    
    
    

<!-- end list -->

  - **[vite-plugin-html](https://www.npmjs.com/package/vite-plugin-html)** — позволяет кастомизировать HTML-файл во время сборки:

<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
import htmlPlugin from 'vite-plugin-html';

export default defineConfig({
  plugins: [htmlPlugin({ inject: { data: { title: 'My App' } } })]
}); 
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













  - **[vite-plugin-markdown](https://www.npmjs.com/package/vite-plugin-markdown)** — импортирует Markdown-файлы в различных форматах:

<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
import mdPlugin from 'vite-plugin-md';

export default defineConfig({
  plugins: [mdPlugin()]
}); 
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













  - **[vite-plugin-lib-assets](https://www.npmjs.com/search?q=vite%20plugin%20image%20opti)** — управляет ресурсами в режиме библиотеки. Плагин извлекает ресурсы, вместо того, чтобы внедрять их в код:

<div class="code-block code-block_theme_light">

<div class="code-block__tools">

Скопировать код



<div class="scrollable-default scrollable scrollable_theme_light code-block__scrollable">

<div>



<div class="scrollable__content-wrapper">

<div class="scrollbar-remover scrollable__content-container" tabindex="0" style="--scroll-bar-width: 16px; --scroll-bar-height: 16px;">

<div class="scrollable__content">

``` code-block__code-wrapper
import libAssetsPlugin from '@laynezh/vite-plugin-lib-assets';

export default defineConfig({
  plugins: [libAssetsPlugin({ limit: 8192, outputPath: 'assets' })]
}); 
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















Для Vite существует множество готовых плагинов. Если хотите найти плагин для чего-то конкретного, можно посмотреть список официальных плагинов в [документации Vite](https://vitejs.dev/plugins/) или поискать в [npm](https://www.npmjs.com/search?q=vite-plugin).



## Где искать дополнительные настройки Vite



В документации Vite описаны все доступные настройки. Чтобы найти нужные параметры перейдите в [официальную документацию Vite](https://vitejs.dev/), затем:



  - Зайдите в раздел “[Guide](https://vite.dev/guide/)” — если вам нужны базовые инструкции.
  - Перейдите в раздел “[Config](https://vite.dev/config/)” — если вы ищете описания параметров настройки Vite.
  - Посетите раздел “[Plugins](https://vite.dev/plugins/)” — там можно найти список доступных плагинов.






[Продолжить...](readme7.md)
