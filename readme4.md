

# Что такое сборка





<div id="184f0cc2-6fb6-424d-923a-b2c8635d21e1" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">



В этом уроке поговорим о сборке кода: что это, какие этапы включает и какими инструментами реализуется.







<div class="content-expander content-expander_expanded theory-viewer__block theory-viewer__block_type_action-button">

Начнём\!



<div class="section theory-viewer__block theory-viewer__block_type_dialog markdown_type_theory" data-nested="">

<div class="chat dialog">

<div class="chat__body">

<div class="chat__messages-stack chat__messages-stack_side_right chat__messages-stack_with-top-space">





<div class="chat__messages-stack-content">

<div class="chat__message chat__message_side_right chat__message_type_text dialog__message dialog__message_type_text">

<div class="bubble bubble_side_right bubble_type_text chat__message-bubble chat__message-bubble_type_text">



<div class="Markdown base-markdown base-markdown_with-gallery base-markdown markdown markdown_size_normal markdown_type_default">



Начнём\!





<div class="chat__message-status-box">

















<div id="cf4e582c-fcbc-428d-aee4-bd6da2a3c0c8" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

## Что такое сборка кода



Сборка кода — это процесс, который помогает подготовить файлы перед тем, как пользователь сможет взаимодействовать с приложением.





Процесс сборки можно сравнить с приготовлением обеда: есть отдельные ингредиенты — файлы с кодом, стилями, изображениями. Чтобы получилось готовое блюдо, их нужно обработать, объединить и «приправить».





Технически процесс сборки выглядит так: берутся исходные файлы проекта — HTML, CSS, JavaScript, изображения и другие. Затем, с ними проводятся манипуляции:



  - **Объединение.** Несколько файлов JavaScript или CSS объединяются в один, чтобы уменьшить количество запросов. Это похоже на подготовку к приготовлению обеда — когда все ингредиенты собираются в одну миску.
  - **Оптимизация и минификация.** Убираются лишние пробелы, комментарии и ненужный код, чтобы файлы загружались быстрее. Этап можно сравнить с очисткой и нарезкой овощей.
  - **Преобразование кода.** Например, можно компилировать современные возможности JavaScript в код, который работает в старых версиях браузеров. Преобразование похоже на процесс адаптации рецепта под местные ингредиенты. Такое блюдо получается вкусным, независимо от обстоятельств.
  - **Дополнительные задачи.** Например, оптимизация веса изображений или настройка кеширования для этапа сборки. Всё это в итоге позволяет создать приложение, которое быстро загружается у пользователя и эффективно собирается в процессе подготовки проекта к выкладке. Это можно сравнить с блюдом, которое удовлетворяет всем требованиям.





<div class="content-expander content-expander_expanded theory-viewer__block theory-viewer__block_type_action-button">

Что такое сборка — понятно, но вот в каких ситуациях она нужна?



<div class="section theory-viewer__block theory-viewer__block_type_dialog markdown_type_theory" data-nested="">

<div class="chat dialog">

<div class="chat__body">

<div class="chat__messages-stack chat__messages-stack_side_right chat__messages-stack_with-top-space">





<div class="chat__messages-stack-content">

<div class="chat__message chat__message_side_right chat__message_type_text dialog__message dialog__message_type_text">

<div class="bubble bubble_side_right bubble_type_text chat__message-bubble chat__message-bubble_type_text">



<div class="Markdown base-markdown base-markdown_with-gallery base-markdown markdown markdown_size_normal markdown_type_default">



Что такое сборка — понятно, но вот в каких ситуациях она нужна?





<div class="chat__message-status-box">











<div class="chat__messages-stack chat__messages-stack_side_left chat__messages-stack_with-top-space">





<div class="chat__messages-stack-content">

<div class="chat__message chat__message_side_left chat__message_type_text dialog__message dialog__message_type_text">

<div class="bubble bubble_side_left bubble_type_text chat__message-bubble chat__message-bubble_type_text">

Практикум

<div class="Markdown base-markdown base-markdown_with-gallery base-markdown markdown markdown_size_normal markdown_type_default">



Отличный вопрос\! Давай разбираться.





<div class="chat__message-status-box">

















<div id="65413bdc-6995-46f0-ab22-ee53a7a3b3f7" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

## Когда нужна сборка



Не все проекты требуют сборки. В небольших проектах подключать файлы можно и вручную. Но при работе со средними или большими проектами без неё не обойтись: она помогает оптимизировать загрузку и уменьшить количество запросов файлов.





Чтобы определить нужна ли вам сборка существует «Матрица принятия решения о необходимости сборки»:







![](img/ad6978763feb93785adbd61e3f157bf7f7c18b7a.png)







Каждая ситуация оценивается по шкале от 0 до 3, после чего значения складываются. Если итоговая сумма — 0, сборка не требуется. Если значение от 1 до 2 желательно использовать сборку, особенно при большом количестве ресурсов. А если сумма равна 3 — сборка обязательна.





Например, если в проекте мало кода (0) и среднее количество ресурсов (1), сумма равна 1 — можно обойтись без сборки. А вот если у вас среднее количество кода (1), и много ресурсов (2), в сумме выходит 3 — в этом случае сборка уже необходима.





«Матрица принятия решения о необходимости сборки» всего лишь рекомендация. С опытом вы самостоятельно научитесь понимать, когда применять сборку, а когда — нет.







<div class="section theory-viewer__block theory-viewer__block_type_dialog markdown_type_theory" data-nested="">

<div class="chat dialog">

<div class="chat__body">

<div class="chat__messages-stack chat__messages-stack_side_left chat__messages-stack_with-top-space">





<div class="chat__messages-stack-content">

<div class="chat__message chat__message_side_left chat__message_type_text dialog__message dialog__message_type_text">

<div class="bubble bubble_side_left bubble_type_text chat__message-bubble chat__message-bubble_type_text">

Практикум

<div class="Markdown base-markdown base-markdown_with-gallery base-markdown markdown markdown_size_normal markdown_type_default">



Рассмотрим основные инструменты, которые применяются для сборки кода





<div class="chat__message-status-box">

















<div id="9daf3515-b520-4642-a065-c20a3d893d94" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

## Основные сборщики кода



Вообще, сборщиков много. Мы рассмотрим самые распространённые.



### **Gulp (2013)**



Сборщик с историей, проверенный временем. Для него написано много плагинов. А в вакансиях, связанных с вёрсткой он упоминается чаще остальных, за исключением Webpack.





Gulp помогает автоматизировать рутинные задачи: минификацию JS/CSS, копирование файлов и прочее.





**Плюсы:**



  - Удобен для проектов, в которых основной акцент сделан на вёрстке, а JavaScript используется по минимуму;

  - 
    
    
    
    Высокая скорость благодаря стримам.
    
    



**Минусы:**



  - Не анализирует модули и не строит граф зависимостей между ними (в отличие от Webpack и Rollup);
  - Малоактуален для современных SPA.



Немного терминологии Gulp:



  - Задача (task) — любой набор инструкций, который Gulp может выполнить по вашей команде;
  - Плагин (plugin) — подпрограммы, которые содержат наборы функций для какой-то определенной группы задач. Например, существуют плагины, склеивающие CSS-файлы в один, оптимизирующие изображения, запускающие dev-сервер и много чего ещё;
  - Пайп (pipe) — инструкция в рамках задачи. Что-то очень конкретное, что происходит внутри задачи. Например, копирование файлов из директории src в dist.



Gulp использует streams (потоки), чтобы обрабатывать файлы «на лету». Каждая задача обрабатывает входной файл и передаёт его следующей функции.





Установить Gulp в проект можно введя команду `npm install gulp --save-dev`.





Все настройки пишутся в файле `gulpfile.js`. Вот пример такого конфига:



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
// Импорт основных пакетов
const gulp = require('gulp');                         // основной модуль Gulp
const concat = require('gulp-concat-css');            // объединение нескольких CSS-файлов в один
const plumber = require('gulp-plumber');              // предотвращает остановку задач при ошибках
const del = require('del');                           // утилита для удаления файлов и папок
const browserSync = require('browser-sync').create(); // dev-сервер с автообновлением страницы

// dev-сервер для разработки
function serve() {
  browserSync.init({
    server: {
      baseDir: './dist' // папка, из которой будут обслуживаться файлы
    }
  });
}

// Обработка HTML-файлов
function html() {
  return gulp.src('src/**/*.html')                // берём все HTML-файлы из папки src
    .pipe(plumber())                              // не прерываем поток при возникновении ошибок
    .pipe(gulp.dest('dist/'))                     // копируем файлы в папку dist
    .pipe(browserSync.reload({stream: true}));    // перезагружаем страницу
}

// Обработка CSS-файлов
function css() {
  return gulp.src('src/blocks/**/*.css')          // берём все CSS-файлы из папки blocks
    .pipe(plumber())                              // не прерываем поток при возникновении ошибок
    .pipe(concat('bundle.css'))                   // объединяем CSS-файлы в один
    .pipe(gulp.dest('dist/'))                     // сохраняем итоговый файл в папку dist
    .pipe(browserSync.reload({stream: true}));    // обновляем страницу
}

// Копирование изображений
function images() {
  return gulp.src('src/images/**/*.{jpg,png,svg,gif,ico,webp,avif}') // берём все изображения
    .pipe(gulp.dest('dist/images'))           // копируем их в папку dist/images
    .pipe(browserSync.reload({stream: true})); // обновляем при изменениях
}

// Очистка папки dist перед сборкой
function clean() {
  return del('dist'); // удаляем всю папку dist
}

// Отслеживание изменений в исходных файлах
function watchFiles() {
  gulp.watch(['src/**/*.html'], html);                          // следим за изменениями HTML
  gulp.watch(['src/blocks/**/*.css'], css);                     // следим за изменениями CSS
  gulp.watch(['src/images/**/*.{jpg,png,svg,gif,ico,webp,avif}'], images); // следим за изображениями
}

// Сценарии сборки и запуска

// Очистка dist, затем параллельная обработка HTML, CSS и изображений
const build = gulp.series(clean, gulp.parallel(html, css, images));

// Запуск сборки, сервера и отслеживания изменений
const watchapp = gulp.parallel(build, watchFiles, serve);

// Экспортируем задачи, чтобы можно было запускать их по имени (например: gulp css, gulp clean и т.д.)
exports.html = html;
exports.css = css;
exports.images = images;
exports.clean = clean;
exports.build = build;
exports.watchapp = watchapp;

// Задача по умолчанию
exports.default = watchapp; 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_vertical" style="--scrollbar-offset-size: 714px; --scrollbar-control-size: 304.5px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0.29411764705882354;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_horizontal" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 596.2666666666668px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Краткий экскурс окончен, подробнее можете почитать [в документации](https://gulpjs.com/).







<div id="fe99ef36-a032-46dd-9ba1-be163c1bfd95" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

### **Webpack (2014)**



Webpack появился как более современное решение, потому что приложения стали сложнее. В отличие от Gulp, Webpack не просто выполняет задачи по очереди, а строит граф зависимостей.





**Плюсы:**



  - Гибкость настроек. Webpack хорошо подходит для сложных проектов, например, SPA или крупных приложений с большим количеством модулей и зависимостей;

  - Продвинутый код-сплиттинг, горячая перезагрузка модулей (Hot Module Replacement), tree shaking;

  - 
    
    
    
    Большая экосистема.
    
    



**Минусы:**



  - Сложно конфигурировать. Чтобы разобраться, нужно хорошо знать JavaScript;
  - В режиме разработки запуск dev-сервера может занимать больше времени по сравнению с современными сборщиками, такими как Vite.



Так выглядит процесс сборки Webpack:



![](img/4695050a94e50a84d051c39560adbb0079ec99d9.png "aspect=1")







Webpack находит, какие файлы подключаются друг к другу внутри проекта и собирает их в один или несколько общих файлов — бандлов. Минус такого подхода: браузер получает даже тот код, который не нужен для работы конкретной страницы.





Установить Webpack в проект можно введя команду `npm install webpack webpack-cli --save-dev`.





Все настройки пишутся в файле `webpack.config.js`. Вот пример такого конфига:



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
const webpack = require('webpack');
const path = require('path');                        // модуль для работы с путями
const HtmlWebpackPlugin = require('html-webpack-plugin'); // плагин для обработки HTML
const CopyWebpackPlugin = require('copy-webpack-plugin'); // плагин для копирования файлов
const { CleanWebpackPlugin } = require('clean-webpack-plugin'); // плагин для очистки dist
const MiniCssExtractPlugin = require('mini-css-extract-plugin'); // плагин для работы с CSS

module.exports = {
  mode: 'development',                    // режим сборки: development или production
  entry: './src/index.js',                // точка входа
  output: {
    filename: 'bundle.js',                // выходной JS-файл
    path: path.resolve(__dirname, 'dist'),// выходная папка
    clean: true                           // очищать dist перед каждой сборкой
  },
  module: {
    rules: [
      {
        test: /\.css$/,                  // правило для обработки CSS
        use: [MiniCssExtractPlugin.loader, 'css-loader'], // собираем CSS в отдельный файл
      },
      {
        test: /\.html$/,                // правило для обработки HTML-файлов
        use: ['html-loader']            // позволяет импортировать HTML как модули
      },
      {
        test: /\.(png|jpe?g|gif|svg|ico|webp|avif)$/i, // правило для изображений
        type: 'asset/resource',  // копирует изображение в папку вывода (dist) и возвращает путь к файлу
        generator: {
          filename: 'images/[name][ext]' // шаблон имени выходных файлов
        }
      }
    ]
  },
  plugins: [
    new CleanWebpackPlugin(),                    // очищает dist перед сборкой
    new HtmlWebpackPlugin({
      template: './src/index.html',              // шаблон HTML-файла
    }),
    new MiniCssExtractPlugin({
      filename: 'bundle.css',                    // имя итогового CSS-файла
    }),
    new CopyWebpackPlugin({
      patterns: [
        {
          from: 'src/images',                    // копируем папку с изображениями
          to: 'images'
        }
      ]
    })
  ],
  devServer: {
    static: {
      directory: path.join(__dirname, 'dist'),   // папка, из которой отдавать файлы
    },
    compress: true,                              // включает сжатие
    port: 3000,                                  // порт сервера
    open: true,                                  // открывать в браузере
    hot: true                                    // поддержка HMR
  }
}; 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_vertical" style="--scrollbar-offset-size: 714px; --scrollbar-control-size: 348.8207547169811px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_horizontal" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 584.922711058264px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Документация Webpack доступна [по ссылке](https://webpack-js-org.vercel.app/).







<div id="eaab88ed-1fca-491e-bcbc-df89a5012b05" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

### **Rollup (2015)**



Rollup очень ориентирован на JavaScript — на главной странице их сайта так и написано. Он изначально создавался как сборщик для библиотек и npm-пакетов, а потому оптимизирован для [ES-модулей](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules) и создаёт очень компактные файлы на выходе.





**Плюсы:**



  - Встроенная поддержка tree shaking;

  - Настраивать проще, чем Webpack;

  - 
    
    
    
    Время сборки в большинстве случаев быстрее Webpack.
    
    



**Минусы:**



  - Не очень удобен для сложных приложений, особенно SPA;
  - Плагинов меньше, чем для Webpack;
  - Не все задачи можно решить «из коробки».



Установить Rollup можно командой `npm install rollup --save-dev`.





Все настройки пишутся в файле `rollup.config.js`. Вот пример такого конфига:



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
import del from 'rollup-plugin-delete';            // плагин для удаления файлов и папок
import serve from 'rollup-plugin-serve';           // плагин для запуска dev-сервера
import livereload from 'rollup-plugin-livereload'; // плагин для автообновления страницы при изменениях
import postcss from 'rollup-plugin-postcss';       // плагин для обработки и объединения CSS-файлов
import copy from 'rollup-plugin-copy';             // плагин для копирования файлов и папок

export default {
  input: 'src/index.js',          // точка входа
  output: {
    file: 'dist/bundle.js',      // итоговый файл
    format: 'iife',              // формат вывода итогового файла (для браузера)
    sourcemap: true,             // создаём sourcemap для отладки
  },
  plugins: [
    // Очистка папки dist перед сборкой
    del({ targets: 'dist' }),

    // Обработка CSS: собираем все CSS в один файл
    postcss({
      extensions: ['.css'],           // формат файлов для обработки
      extract: 'dist/bundle.css',     // имя итогового CSS-файла
      sourceMap: true,                // включаем sourcemap для CSS
      minimize: false,                // не минифицируем CSS
    }),

    // Копирование изображений и HTML файлов в папку dist
    copy({
      targets: [
        { src: 'src/images/**/*.{jpg,png,svg,gif,ico,webp,avif}', dest: 'dist/images' },    // копируем все изображения
        { src: 'src/**/*.html', dest: 'dist' },    // копируем все HTML-файлы
      ],
      copyOnce: true,   // копируем файлы только при первом запуске (ускоряет повторные сборки)
      verbose: true,    // показываем логи копирования
    }),

    // dev-сервер для разработки, отдающий папку dist
    serve({
      open: true,             // автоматически открываем браузер при старте dev-сервера
      contentBase: ['dist'],  // папка для отдачи файлов
      port: 3000,             // порт dev-сервера
    }),

    // Автообновление страницы при изменениях в папке dist
    livereload({
      watch: 'dist',    // следим за изменениями в dist
      verbose: true,    // показываем подробные логи
    }),
  ],

  // Настройки наблюдения за изменениями в исходниках
  watch: {
    include: 'src/**', // следим за всеми файлами в папке src
  },
}; 
```

<div>









<div class="section scrollbar-default scrollbar scrollbar_vertical scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_vertical" style="--scrollbar-offset-size: 714px; --scrollbar-control-size: 393.3510638297872px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">









<div class="section scrollbar-default scrollbar scrollbar_horizontal scrollbar_compact scrollable__scrollbar scrollable__scrollbar_type_horizontal" style="--scrollbar-offset-size: 688px; --scrollbar-control-size: 514.560669456067px; --scrollbar-control-container-size: 100%; --scrollbar-scale: 1; --scrollbar-control-offset: 0;">

<div class="scrollbar__control-container">

<div class="scrollbar__control">

<div class="scrollbar__control-line">















Подробную информацию по использованию Rollup вы можете найти в [документации](https://rollupjs.org/).







<div id="fe6382c5-a1c8-4583-a44c-d87a51f6e3e6" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

### **Vite (2020)**



Сборщик Vite — быстрый и удобный инструмент для разработки современных приложений, особенно SPA и проектов на Vue, React и других фреймворках. В основе Vite лежит современный подход к сборке: для разработки он использует нативные ES-модули и быстрый dev-сервер, а для сборки под продакшен — Rollup под капотом..





Рассмотрим предпосылки, которые привели к его появлению.







<div class="content-expander content-expander_expanded theory-viewer__block theory-viewer__block_type_action-button">

Вперёд



<div id="201c5196-9a1e-421b-bcff-6b0f3bf0b9ee" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">



Со временем приложения становились всё сложнее, что привело к увеличению объёма JavaScript-кода и вызвало ряд серьёзных проблем:



  - **Долгий запуск сервера разработки.** Крупные проекты могут включать тысячи модулей, из-за чего возникает «бутылочное горлышко» — узкое место, для производительности. В таких случаях на запуск dev-сервера может потребоваться большое количество времени, иногда больше минуты;
  - **Медленная замена модулей в реальном времени.** Даже незначительные изменения в коде заставляют сборщик пересоздавать бандлы. В результате обновление страницы при изменениях кода занимает несколько секунд, тогда как в идеале оно должно происходить почти мгновенно.



К тому же, настройка таких сборщиков, как Webpack, часто бывает трудоёмкой: приходится создавать отдельные конфигурации под разные окружения (например, для разработки и продакшена). Каждая такая конфигурация может насчитывать сотни строк.





Решить эти проблемы взялся сборщик [Vite](https://vitejs.dev/).





Его основные плюсы:



  - Следует принципу zero-config — для небольших проектов достаточно просто установить зависимости и можно сразу приступать к разработке, без написания конфигурации;
  - «Из коробки» поддерживает быстрый dev-сервер со встроенной горячей заменой модулей;
  - Автоматически воспринимает любые файлы с расширением `.module.css` как CSS-модули без дополнительной настройки;
  - Автоматически применяет настройки из существующего конфига PostCSS ко всем импортируемым CSS-файлам.



Минусы:



  - Завязан на современную экосистему: ES-модули и ESM-совместимые пакеты.



Vite улучшает скорость запуска dev-сервера за счёт того, что разделяет модули на две категории: source code (исходный код) и dependencies (зависимости). Разберём эти категории по отдельности.





**Vite и исходный код**





Вместо предварительной сборки всех модулей в один бандл, Vite обрабатывает исходные JavaScript-файлы и отдает их браузеру в виде ES-модулей:







![](img/420cb76d260b2c288a4d10244687880086b83322.png "aspect=1")







Такой подход основан на динамическом импорте и позволяет браузеру запрашивать и загружать только те файлы, которые действительно нужны на текущем этапе.





**Vite и зависимости**





Вторая категория кода, которую Vite выделяет в приложении, — это зависимости, например, библиотеки установленные через `npm`.





Vite исходит из идеи, что зависимости — это JavaScript-код, который не меняется в процессе разработки. Значит, перед запуском сборки можно преобразовать код библиотеки в формат ES-модулей, объединить их в общий модуль и отдавать его браузеру по запросу — в терминологии Vite этот процесс называется пре-бандлинг, или [dependency pre-bundling](https://vitejs.dev/guide/dep-pre-bundling.html). Объединённые модули Vite кеширует в специальной папке `node_modules/.vite`, чтобы снова использовать их при следующем запуске. По каким признакам он обновляет этот кеш, описано в [документации](https://vitejs.dev/guide/dep-pre-bundling.html#caching).





Причина объединения модулей в общий модуль заключается в том, что многие библиотеки содержат десятки, а иногда и сотни внутренних модулей. Если отдавать их браузеру по отдельности, это приведёт к множеству сетевых запросов и ухудшит скорость загрузки страницы.





Документацию для Vite вы найдёте [по ссылке](https://vite.dev/guide/), а процесс установки и настройки сборщика Vite мы разберем в следующих уроках.







<div class="content-expander content-expander_expanded theory-viewer__block theory-viewer__block_type_action-button">

К итогам



<div class="section theory-viewer__block theory-viewer__block_type_dialog markdown_type_theory" data-nested="">

<div class="chat dialog">

<div class="chat__body">

<div class="chat__messages-stack chat__messages-stack_side_right chat__messages-stack_with-top-space">





<div class="chat__messages-stack-content">

<div class="chat__message chat__message_side_right chat__message_type_text dialog__message dialog__message_type_text">

<div class="bubble bubble_side_right bubble_type_text chat__message-bubble chat__message-bubble_type_text">



<div class="Markdown base-markdown base-markdown_with-gallery base-markdown markdown markdown_size_normal markdown_type_default">



К итогам





<div class="chat__message-status-box">

















<div id="56a2ef4d-eb7d-413a-a3e3-4f50c23861f5" class="section theory-viewer__block theory-viewer__block_type_markdown">

<div class="Markdown base-markdown base-markdown_with-gallery markdown markdown_size_normal markdown_type_theory full-markdown">

### Что в итоге

  - Если ваш проект небольшой, с акцентом на вёрстку и минимальным количеством JavaScript — вам вполне хватит Gulp;
  - Если создаётся сложное приложение → Webpack даёт больше контроля;
  - Если пишете библиотеку → Rollup поможет получить очень компактные файлы на выходе;
  - Если вы работаете в современной экосистеме и не зависите от устаревших технологий → используйте Vite. Он поможет ускорить разработку и улучшить производительность в режиме разработки.










[Продолжить...](readme5.md)
