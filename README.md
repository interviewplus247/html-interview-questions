# HTML Interview Questions & Answers

> A curated list of HTML interview questions covering Fundamentals, Text Formatting, Links & Navigation, Images & Media, Audio & Video, Lists, Tables, Forms Basics, Form Input Types, Form Validation, Semantic HTML, Accessibility, SEO, Performance, Meta Tags & Head, and HTML APIs & Advanced Concepts — each with a clear explanation and code example where applicable.

---

### Table of Contents

<details open>
<summary>
Hide/Show table of contents
</summary>

| No. | Questions |
| --- | --------- |
|     | **HTML Fundamentals** |
| 1 | [What is HTML?](#what-is-html) |
| 2 | [What is the latest version of HTML?](#what-is-the-latest-version-of-html) |
| 3 | [What is the difference between HTML and XHTML?](#what-is-the-difference-between-html-and-xhtml) |
| 4 | [What is the basic structure of an HTML document?](#what-is-the-basic-structure-of-an-html-document) |
| 5 | [What is the purpose of `<!DOCTYPE html>`?](#what-is-the-purpose-of-doctype-html) |
| 6 | [What is the role of the `<html>` tag?](#what-is-the-role-of-the-html-tag) |
| 7 | [What is the difference between `<head>` and `<body>`?](#what-is-the-difference-between-head-and-body) |
| 8 | [What are HTML elements?](#what-are-html-elements) |
| 9 | [What are HTML tags?](#what-are-html-tags) |
| 10 | [What are HTML attributes?](#what-are-html-attributes) |
| 11 | [What is the difference between an element and a tag?](#what-is-the-difference-between-an-element-and-a-tag) |
| 12 | [What are void elements in HTML?](#what-are-void-elements-in-html) |
| 13 | [What are semantic elements in HTML?](#what-are-semantic-elements-in-html) |
| 14 | [What is the difference between block-level and inline elements?](#what-is-the-difference-between-block-level-and-inline-elements) |
| 15 | [What happens if HTML tags are not closed properly?](#what-happens-if-html-tags-are-not-closed-properly) |
|     | **Text Formatting** |
| 16 | [What is the difference between `<b>` and `<strong>`?](#what-is-the-difference-between-b-and-strong) |
| 17 | [What is the difference between `<i>` and `<em>`?](#what-is-the-difference-between-i-and-em) |
| 18 | [What is the use of the `<mark>` tag?](#what-is-the-use-of-the-mark-tag) |
| 19 | [What is the use of the `<small>` tag?](#what-is-the-use-of-the-small-tag) |
| 20 | [What is the use of the `<del>` tag?](#what-is-the-use-of-the-del-tag) |
| 21 | [What is the use of the `<ins>` tag?](#what-is-the-use-of-the-ins-tag) |
| 22 | [What is the difference between `<sub>` and `<sup>`?](#what-is-the-difference-between-sub-and-sup) |
| 23 | [What is the use of the `<pre>` tag?](#what-is-the-use-of-the-pre-tag) |
| 24 | [What is the use of the `<code>` tag?](#what-is-the-use-of-the-code-tag) |
| 25 | [What is the use of the `<blockquote>` tag?](#what-is-the-use-of-the-blockquote-tag) |
| 26 | [What is the use of the `<q>` tag?](#what-is-the-use-of-the-q-tag) |
| 27 | [What is the difference between `<br>` and `<hr>`?](#what-is-the-difference-between-br-and-hr) |
| 28 | [What is the use of heading tags from `<h1>` to `<h6>`?](#what-is-the-use-of-heading-tags-from-h1-to-h6) |
| 29 | [How many `<h1>` tags should a page ideally have?](#how-many-h1-tags-should-a-page-ideally-have) |
| 30 | [Why is heading hierarchy important?](#why-is-heading-hierarchy-important) |
|     | **Links and Navigation** |
| 31 | [What is the use of the `<a>` tag?](#what-is-the-use-of-the-a-tag) |
| 32 | [What is the href attribute?](#what-is-the-href-attribute) |
| 33 | [What is the difference between absolute and relative URLs?](#what-is-the-difference-between-absolute-and-relative-urls) |
| 34 | [What is the use of target="_blank"?](#what-is-the-use-of-target_blank) |
| 35 | [What is the security risk of target="_blank"?](#what-is-the-security-risk-of-target_blank) |
| 36 | [What is the use of rel="noopener noreferrer"?](#what-is-the-use-of-relnoopener-noreferrer) |
| 37 | [How do you create an email link in HTML?](#how-do-you-create-an-email-link-in-html) |
| 38 | [How do you create a telephone link in HTML?](#how-do-you-create-a-telephone-link-in-html) |
| 39 | [How do you create an anchor link within the same page?](#how-do-you-create-an-anchor-link-within-the-same-page) |
| 40 | [What is the difference between navigation links and normal links?](#what-is-the-difference-between-navigation-links-and-normal-links) |
| 41 | [What is the use of the `<nav>` tag?](#what-is-the-use-of-the-nav-tag) |
| 42 | [How do breadcrumbs help in HTML navigation?](#how-do-breadcrumbs-help-in-html-navigation) |
| 43 | [What is a skip link?](#what-is-a-skip-link) |
| 44 | [Why are skip links important for accessibility?](#why-are-skip-links-important-for-accessibility) |
| 45 | [How do you make links accessible?](#how-do-you-make-links-accessible) |
|     | **Images and Media** |
| 46 | [What is the use of the `<img>` tag?](#what-is-the-use-of-the-img-tag) |
| 47 | [What is the purpose of the alt attribute?](#what-is-the-purpose-of-the-alt-attribute) |
| 48 | [What should be written in alt text?](#what-should-be-written-in-alt-text) |
| 49 | [When should alt="" be used?](#when-should-alt-be-used) |
| 50 | [What is the difference between src and srcset?](#what-is-the-difference-between-src-and-srcset) |
| 51 | [What is the use of the `<picture>` element?](#what-is-the-use-of-the-picture-element) |
| 52 | [What is responsive image loading?](#what-is-responsive-image-loading) |
| 53 | [What is lazy loading in images?](#what-is-lazy-loading-in-images) |
| 54 | [What is the use of loading="lazy"?](#what-is-the-use-of-loadinglazy) |
| 55 | [What is the use of the `<figure>` tag?](#what-is-the-use-of-the-figure-tag) |
| 56 | [What is the use of the `<figcaption>` tag?](#what-is-the-use-of-the-figcaption-tag) |
| 57 | [What image formats are commonly used on the web?](#what-image-formats-are-commonly-used-on-the-web) |
| 58 | [What is the difference between PNG, JPEG, SVG and WebP?](#what-is-the-difference-between-png-jpeg-svg-and-webp) |
| 59 | [Why is SVG useful in HTML?](#why-is-svg-useful-in-html) |
| 60 | [How do you embed an SVG in HTML?](#how-do-you-embed-an-svg-in-html) |
|     | **Audio and Video** |
| 61 | [What is the use of the `<audio>` tag?](#what-is-the-use-of-the-audio-tag) |
| 62 | [What is the use of the `<video>` tag?](#what-is-the-use-of-the-video-tag) |
| 63 | [What is the use of the controls attribute?](#what-is-the-use-of-the-controls-attribute) |
| 64 | [What is the use of the autoplay attribute?](#what-is-the-use-of-the-autoplay-attribute) |
| 65 | [Why is autoplay often blocked by browsers?](#why-is-autoplay-often-blocked-by-browsers) |
| 66 | [What is the use of the muted attribute?](#what-is-the-use-of-the-muted-attribute) |
| 67 | [What is the use of the poster attribute in video?](#what-is-the-use-of-the-poster-attribute-in-video) |
| 68 | [What is the use of the `<source>` tag?](#what-is-the-use-of-the-source-tag) |
| 69 | [Why should multiple media formats be provided?](#why-should-multiple-media-formats-be-provided) |
| 70 | [What is the use of the `<track>` tag?](#what-is-the-use-of-the-track-tag) |
| 71 | [What are captions in video?](#what-are-captions-in-video) |
| 72 | [What are subtitles in video?](#what-are-subtitles-in-video) |
| 73 | [What is the difference between captions and subtitles?](#what-is-the-difference-between-captions-and-subtitles) |
| 74 | [How do you make videos accessible?](#how-do-you-make-videos-accessible) |
| 75 | [What are common performance concerns with HTML media?](#what-are-common-performance-concerns-with-html-media) |
|     | **Lists** |
| 76 | [What is the use of the `<ul>` tag?](#what-is-the-use-of-the-ul-tag) |
| 77 | [What is the use of the `<ol>` tag?](#what-is-the-use-of-the-ol-tag) |
| 78 | [What is the use of the `<li>` tag?](#what-is-the-use-of-the-li-tag) |
| 79 | [What is the use of the `<dl>` tag?](#what-is-the-use-of-the-dl-tag) |
| 80 | [What is the use of the `<dt>` tag?](#what-is-the-use-of-the-dt-tag) |
| 81 | [What is the use of the `<dd>` tag?](#what-is-the-use-of-the-dd-tag) |
| 82 | [What is the difference between ordered and unordered lists?](#what-is-the-difference-between-ordered-and-unordered-lists) |
| 83 | [How do you create nested lists in HTML?](#how-do-you-create-nested-lists-in-html) |
| 84 | [What is the use of the start attribute in ordered lists?](#what-is-the-use-of-the-start-attribute-in-ordered-lists) |
| 85 | [What is the use of the reversed attribute in ordered lists?](#what-is-the-use-of-the-reversed-attribute-in-ordered-lists) |
|     | **Tables** |
| 86 | [What is the use of the `<table>` tag?](#what-is-the-use-of-the-table-tag) |
| 87 | [What is the use of the `<tr>` tag?](#what-is-the-use-of-the-tr-tag) |
| 88 | [What is the use of the `<td>` tag?](#what-is-the-use-of-the-td-tag) |
| 89 | [What is the use of the `<th>` tag?](#what-is-the-use-of-the-th-tag) |
| 90 | [What is the difference between `<td>` and `<th>`?](#what-is-the-difference-between-td-and-th) |
| 91 | [What is the use of the `<thead>` tag?](#what-is-the-use-of-the-thead-tag) |
| 92 | [What is the use of the `<tbody>` tag?](#what-is-the-use-of-the-tbody-tag) |
| 93 | [What is the use of the `<tfoot>` tag?](#what-is-the-use-of-the-tfoot-tag) |
| 94 | [What is the use of the `<caption>` tag?](#what-is-the-use-of-the-caption-tag) |
| 95 | [What is the use of colspan?](#what-is-the-use-of-colspan) |
| 96 | [What is the use of rowspan?](#what-is-the-use-of-rowspan) |
| 97 | [What is the use of the scope attribute?](#what-is-the-use-of-the-scope-attribute) |
| 98 | [How do you make tables accessible?](#how-do-you-make-tables-accessible) |
| 99 | [When should tables be avoided?](#when-should-tables-be-avoided) |
| 100 | [What is the difference between layout tables and data tables?](#what-is-the-difference-between-layout-tables-and-data-tables) |
|     | **Forms Basics** |
| 101 | [What is the use of the `<form>` tag?](#what-is-the-use-of-the-form-tag) |
| 102 | [What is the use of the action attribute?](#what-is-the-use-of-the-action-attribute) |
| 103 | [What is the use of the method attribute?](#what-is-the-use-of-the-method-attribute) |
| 104 | [What is the difference between GET and POST in forms?](#what-is-the-difference-between-get-and-post-in-forms) |
| 105 | [What is the use of the `<input>` tag?](#what-is-the-use-of-the-input-tag) |
| 106 | [What is the use of the `<label>` tag?](#what-is-the-use-of-the-label-tag) |
| 107 | [Why should every input have a label?](#why-should-every-input-have-a-label) |
| 108 | [What is the use of the for attribute in `<label>`?](#what-is-the-use-of-the-for-attribute-in-label) |
| 109 | [What is the use of the id attribute in form controls?](#what-is-the-use-of-the-id-attribute-in-form-controls) |
| 110 | [What is the use of the name attribute in form controls?](#what-is-the-use-of-the-name-attribute-in-form-controls) |
| 111 | [What is the difference between id and name?](#what-is-the-difference-between-id-and-name) |
| 112 | [What is the use of the placeholder attribute?](#what-is-the-use-of-the-placeholder-attribute) |
| 113 | [Why should placeholder not replace label?](#why-should-placeholder-not-replace-label) |
| 114 | [What is the use of the `<textarea>` tag?](#what-is-the-use-of-the-textarea-tag) |
| 115 | [What is the use of the `<select>` tag?](#what-is-the-use-of-the-select-tag) |
|     | **Form Input Types** |
| 116 | [What is the use of input type="text"?](#what-is-the-use-of-input-typetext) |
| 117 | [What is the use of input type="email"?](#what-is-the-use-of-input-typeemail) |
| 118 | [What is the use of input type="password"?](#what-is-the-use-of-input-typepassword) |
| 119 | [What is the use of input type="number"?](#what-is-the-use-of-input-typenumber) |
| 120 | [What is the use of input type="date"?](#what-is-the-use-of-input-typedate) |
| 121 | [What is the use of input type="time"?](#what-is-the-use-of-input-typetime) |
| 122 | [What is the use of input type="datetime-local"?](#what-is-the-use-of-input-typedatetime-local) |
| 123 | [What is the use of input type="checkbox"?](#what-is-the-use-of-input-typecheckbox) |
| 124 | [What is the use of input type="radio"?](#what-is-the-use-of-input-typeradio) |
| 125 | [What is the difference between checkbox and radio button?](#what-is-the-difference-between-checkbox-and-radio-button) |
| 126 | [What is the use of input type="file"?](#what-is-the-use-of-input-typefile) |
| 127 | [What is the use of input type="hidden"?](#what-is-the-use-of-input-typehidden) |
| 128 | [What is the use of input type="range"?](#what-is-the-use-of-input-typerange) |
| 129 | [What is the use of input type="color"?](#what-is-the-use-of-input-typecolor) |
| 130 | [What is the use of input type="search"?](#what-is-the-use-of-input-typesearch) |
|     | **Form Validation** |
| 131 | [What is HTML5 form validation?](#what-is-html5-form-validation) |
| 132 | [What is the use of the required attribute?](#what-is-the-use-of-the-required-attribute) |
| 133 | [What is the use of the min attribute?](#what-is-the-use-of-the-min-attribute) |
| 134 | [What is the use of the max attribute?](#what-is-the-use-of-the-max-attribute) |
| 135 | [What is the use of the minlength attribute?](#what-is-the-use-of-the-minlength-attribute) |
| 136 | [What is the use of the maxlength attribute?](#what-is-the-use-of-the-maxlength-attribute) |
| 137 | [What is the use of the pattern attribute?](#what-is-the-use-of-the-pattern-attribute) |
| 138 | [What is the use of the step attribute?](#what-is-the-use-of-the-step-attribute) |
| 139 | [What is the use of the disabled attribute?](#what-is-the-use-of-the-disabled-attribute) |
| 140 | [What is the use of the readonly attribute?](#what-is-the-use-of-the-readonly-attribute) |
| 141 | [What is the difference between disabled and readonly?](#what-is-the-difference-between-disabled-and-readonly) |
| 142 | [What is the use of novalidate?](#what-is-the-use-of-novalidate) |
| 143 | [What is the use of autocomplete?](#what-is-the-use-of-autocomplete) |
| 144 | [What is the use of autofocus?](#what-is-the-use-of-autofocus) |
| 145 | [How do you improve form accessibility?](#how-do-you-improve-form-accessibility) |
|     | **Semantic HTML** |
| 146 | [What is semantic HTML?](#what-is-semantic-html) |
| 147 | [Why is semantic HTML important?](#why-is-semantic-html-important) |
| 148 | [What is the use of the `<header>` tag?](#what-is-the-use-of-the-header-tag) |
| 149 | [What is the use of the `<footer>` tag?](#what-is-the-use-of-the-footer-tag) |
| 150 | [What is the use of the `<main>` tag?](#what-is-the-use-of-the-main-tag) |
| 151 | [What is the use of the `<section>` tag?](#what-is-the-use-of-the-section-tag) |
| 152 | [What is the use of the `<article>` tag?](#what-is-the-use-of-the-article-tag) |
| 153 | [What is the use of the `<aside>` tag?](#what-is-the-use-of-the-aside-tag) |
| 154 | [What is the use of the `<address>` tag?](#what-is-the-use-of-the-address-tag) |
| 155 | [What is the difference between `<section>` and `<div>`?](#what-is-the-difference-between-section-and-div) |
| 156 | [What is the difference between `<article>` and `<section>`?](#what-is-the-difference-between-article-and-section) |
| 157 | [What is the difference between `<main>` and `<body>`?](#what-is-the-difference-between-main-and-body) |
| 158 | [Can a page have multiple `<main>` elements?](#can-a-page-have-multiple-main-elements) |
| 159 | [Can a page have multiple `<header>` elements?](#can-a-page-have-multiple-header-elements) |
| 160 | [Can a page have multiple `<footer>` elements?](#can-a-page-have-multiple-footer-elements) |
|     | **Accessibility** |
| 161 | [What is web accessibility?](#what-is-web-accessibility) |
| 162 | [Why is accessibility important in HTML?](#why-is-accessibility-important-in-html) |
| 163 | [What is ARIA?](#what-is-aria) |
| 164 | [When should ARIA be used?](#when-should-aria-be-used) |
| 165 | [What is the first rule of ARIA?](#what-is-the-first-rule-of-aria) |
| 166 | [What are ARIA roles?](#what-are-aria-roles) |
| 167 | [What are ARIA attributes?](#what-are-aria-attributes) |
| 168 | [What is aria-label?](#what-is-aria-label) |
| 169 | [What is aria-labelledby?](#what-is-aria-labelledby) |
| 170 | [What is aria-describedby?](#what-is-aria-describedby) |
| 171 | [What is the difference between aria-label and aria-labelledby?](#what-is-the-difference-between-aria-label-and-aria-labelledby) |
| 172 | [What is role="button"?](#what-is-rolebutton) |
| 173 | [Why should native HTML elements be preferred over ARIA?](#why-should-native-html-elements-be-preferred-over-aria) |
| 174 | [What is keyboard accessibility?](#what-is-keyboard-accessibility) |
| 175 | [What is focus management?](#what-is-focus-management) |
| 176 | [What is the use of tabindex?](#what-is-the-use-of-tabindex) |
| 177 | [What is the difference between tabindex="0" and tabindex="-1"?](#what-is-the-difference-between-tabindex0-and-tabindex-1) |
| 178 | [Why should positive tabindex values be avoided?](#why-should-positive-tabindex-values-be-avoided) |
| 179 | [What is screen reader support?](#what-is-screen-reader-support) |
| 180 | [How do you make images accessible?](#how-do-you-make-images-accessible) |
| 181 | [How do you make forms accessible?](#how-do-you-make-forms-accessible) |
| 182 | [How do you make tables accessible?](#how-do-you-make-tables-accessible-1) |
| 183 | [How do you make modals accessible?](#how-do-you-make-modals-accessible) |
| 184 | [What is a landmark role?](#what-is-a-landmark-role) |
| 185 | [What are common HTML accessibility mistakes?](#what-are-common-html-accessibility-mistakes) |
|     | **SEO (Search Engine Optimisation)** |
| 186 | [How does HTML affect SEO?](#how-does-html-affect-seo) |
| 187 | [What is the use of the `<title>` tag?](#what-is-the-use-of-the-title-tag) |
| 188 | [What is the use of the meta description tag?](#what-is-the-use-of-the-meta-description-tag) |
| 189 | [What is the use of heading tags in SEO?](#what-is-the-use-of-heading-tags-in-seo) |
| 190 | [Why is semantic HTML useful for SEO?](#why-is-semantic-html-useful-for-seo) |
| 191 | [What is canonical URL?](#what-is-canonical-url) |
| 192 | [How do you define a canonical URL in HTML?](#how-do-you-define-a-canonical-url-in-html) |
| 193 | [What is the use of the robots meta tag?](#what-is-the-use-of-the-robots-meta-tag) |
| 194 | [What is Open Graph metadata?](#what-is-open-graph-metadata) |
| 195 | [What is Twitter Card metadata?](#what-is-twitter-card-metadata) |
| 196 | [What is structured data?](#what-is-structured-data) |
| 197 | [What is JSON-LD?](#what-is-json-ld) |
| 198 | [How do image alt attributes help SEO?](#how-do-image-alt-attributes-help-seo) |
| 199 | [What is the impact of duplicate title tags?](#what-is-the-impact-of-duplicate-title-tags) |
| 200 | [What are common HTML SEO mistakes?](#what-are-common-html-seo-mistakes) |
|     | **Performance** |
| 201 | [How can HTML affect page performance?](#how-can-html-affect-page-performance) |
| 202 | [What is the critical rendering path?](#what-is-the-critical-rendering-path) |
| 203 | [What is a render-blocking resource?](#what-is-a-render-blocking-resource) |
| 204 | [How do you load CSS efficiently in HTML?](#how-do-you-load-css-efficiently-in-html) |
| 205 | [How do you load JavaScript efficiently in HTML?](#how-do-you-load-javascript-efficiently-in-html) |
| 206 | [What is the difference between async and defer?](#what-is-the-difference-between-async-and-defer) |
| 207 | [When should defer be used?](#when-should-defer-be-used) |
| 208 | [When should async be used?](#when-should-async-be-used) |
| 209 | [What is preload in HTML?](#what-is-preload-in-html) |
| 210 | [What is prefetch in HTML?](#what-is-prefetch-in-html) |
| 211 | [What is preconnect in HTML?](#what-is-preconnect-in-html) |
| 212 | [What is dns-prefetch in HTML?](#what-is-dns-prefetch-in-html) |
| 213 | [What is lazy loading?](#what-is-lazy-loading) |
| 214 | [How do responsive images improve performance?](#how-do-responsive-images-improve-performance) |
| 215 | [How do you reduce layout shift using HTML?](#how-do-you-reduce-layout-shift-using-html) |
|     | **Meta Tags and Head** |
| 216 | [What is the use of the `<meta>` tag?](#what-is-the-use-of-the-meta-tag) |
| 217 | [What is the viewport meta tag?](#what-is-the-viewport-meta-tag) |
| 218 | [Why is the viewport meta tag important for responsive design?](#why-is-the-viewport-meta-tag-important-for-responsive-design) |
| 219 | [What is character encoding?](#what-is-character-encoding) |
| 220 | [What is the use of `<meta charset="UTF-8">`?](#what-is-the-use-of-meta-charsetutf-8) |
| 221 | [What is the use of the `<link>` tag?](#what-is-the-use-of-the-link-tag) |
| 222 | [What is the use of the `<base>` tag?](#what-is-the-use-of-the-base-tag) |
| 223 | [What is favicon?](#what-is-favicon) |
| 224 | [How do you add favicon in HTML?](#how-do-you-add-favicon-in-html) |
| 225 | [What is the use of theme-color meta tag?](#what-is-the-use-of-theme-color-meta-tag) |
|     | **HTML APIs and Advanced Concepts** |
| 226 | [What is the Web Storage API?](#what-is-the-web-storage-api) |
| 227 | [What is the difference between localStorage and sessionStorage?](#what-is-the-difference-between-localstorage-and-sessionstorage) |
| 228 | [What is IndexedDB?](#what-is-indexeddb) |
| 229 | [What is the History API?](#what-is-the-history-api) |
| 230 | [What is the Geolocation API?](#what-is-the-geolocation-api) |
| 231 | [What is the Drag and Drop API?](#what-is-the-drag-and-drop-api) |
| 232 | [What is the Clipboard API?](#what-is-the-clipboard-api) |
| 233 | [What is the Fullscreen API?](#what-is-the-fullscreen-api) |
| 234 | [What is the Canvas API?](#what-is-the-canvas-api) |
| 235 | [What is the difference between Canvas and SVG?](#what-is-the-difference-between-canvas-and-svg) |
| 236 | [What is the use of the `<canvas>` tag?](#what-is-the-use-of-the-canvas-tag) |
| 237 | [What is the use of the `<template>` tag?](#what-is-the-use-of-the-template-tag) |
| 238 | [What is the use of the `<slot>` tag?](#what-is-the-use-of-the-slot-tag) |
| 239 | [What are Web Components?](#what-are-web-components) |
| 240 | [What is Shadow DOM?](#what-is-shadow-dom) |
| 241 | [What is the Web Workers API?](#what-is-the-web-workers-api) |
| 242 | [What is the Fetch API?](#what-is-the-fetch-api) |
| 243 | [What is the Intersection Observer API?](#what-is-the-intersection-observer-api) |
| 244 | [What is the contenteditable attribute?](#what-is-the-contenteditable-attribute) |
| 245 | [What is the `<dialog>` element?](#what-is-the-dialog-element) |
| 246 | [What is the `<details>` and `<summary>` element?](#what-is-the-details-and-summary-element) |
| 247 | [What are data-* attributes?](#what-are-data--attributes) |
| 248 | [What is the difference between defer scripts and DOMContentLoaded?](#what-is-the-difference-between-defer-scripts-and-domcontentloaded) |
| 249 | [What are common HTML security best practices?](#what-are-common-html-security-best-practices) |
| 250 | [What is the use of the sandbox attribute in iframe?](#what-is-the-use-of-the-sandbox-attribute-in-iframe) |

</details>

---

## HTML Fundamentals

1. ### What is HTML?

   **HTML (HyperText Markup Language)** is the standard markup language used to create web pages. It describes the **structure and meaning** of content using elements (tags such as `<p>`, `<a>`, `<img>`). Browsers parse the markup and render text, images, and multimedia. HTML files are plain text files with a `.html` or `.htm` extension. HTML is not a programming language — it has no logic or control flow; it is a *declarative* language that describes document structure.

   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
     <meta charset="UTF-8">
     <title>My First Page</title>
   </head>
   <body>
     <h1>Hello, World!</h1>
     <p>This paragraph is structured content described by HTML.</p>
   </body>
   </html>
   ```

   **[⬆ Back to Top](#table-of-contents)**

2. ### What is the latest version of HTML?

   The current specification is the **HTML Living Standard**, maintained by the **Web Hypertext Application Technology Working Group (WHATWG)**. It supersedes HTML5 and is **continuously updated** rather than released in numbered versions. Many people still informally refer to it as "HTML5". The Living Standard model means new elements and APIs (like `<dialog>` or lazy loading) are added incrementally as browsers implement them, rather than waiting for a major version release.

   **[⬆ Back to Top](#table-of-contents)**

3. ### What is the difference between HTML and XHTML?

   | Aspect | HTML | XHTML |
   | --- | --- | --- |
   | **Parsing** | Forgiving (error-tolerant) | Strict (XML parser) |
   | **Closing tags** | Optional in some cases | Mandatory for all elements |
   | **Attribute quotes** | Optional | Required |
   | **Case sensitivity** | Case-insensitive tags | Lowercase tags required |
   | **MIME type** | `text/html` | `application/xhtml+xml` |
   | **Void elements** | `<br>` | `<br />` (must self-close) |

   HTML allows omitted closing tags and unquoted attribute values. **XHTML** is a stricter, XML-based variant requiring well-formed markup: every tag closed, attribute values quoted, and tags properly nested. Because of its strictness, browsers parse XHTML using an XML parser, which will refuse to render malformed markup.

   **[⬆ Back to Top](#table-of-contents)**

4. ### What is the basic structure of an HTML document?

   A minimal document includes a **document type declaration**, a root `<html>` element containing a `<head>` and a `<body>` section:

   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1">
     <title>Document Title</title>
   </head>
   <body>
     <!-- page content -->
   </body>
   </html>
   ```

   `<!DOCTYPE html>` tells the browser to use **standards mode**. The `<head>` contains metadata such as `<title>`, `<meta>`, and `<link>`. The `<body>` holds the content visible to the user.

   **[⬆ Back to Top](#table-of-contents)**

5. ### What is the purpose of `<!DOCTYPE html>`?

   The doctype declaration appears at the very top of the document and instructs the browser which HTML specification to follow. For the HTML Living Standard, the doctype is simply `<!DOCTYPE html>` **without a version number**. Its main job is to trigger **standards mode** (as opposed to **quirks mode**), ensuring consistent, spec-compliant rendering across browsers. Without it, browsers fall back to quirks mode, which emulates legacy behavior (e.g., the old box model) and causes layout inconsistencies.

   **[⬆ Back to Top](#table-of-contents)**

6. ### What is the role of the `<html>` tag?

   The `<html>` element is the **root** of an HTML document. It wraps all other elements (except the doctype). It commonly carries the `lang` attribute to specify the document language, which aids screen readers (pronunciation) and search engines:

   ```html
   <html lang="en">
   ```

   Setting `lang` correctly is an accessibility best practice — screen readers use it to select the correct voice and pronunciation rules.

   **[⬆ Back to Top](#table-of-contents)**

7. ### What is the difference between `<head>` and `<body>`?

   The `<head>` element contains **metadata** — information about the document that is *not* rendered as page content. Examples: `<meta>` tags (charset, viewport), `<title>` (tab text), `<link>` (stylesheets, icons), and `<script>` tags. The `<body>` element contains the **visible content** (headings, paragraphs, images, forms) that the browser presents to the user.

   | `<head>` | `<body>` |
   | --- | --- |
   | Metadata, not rendered | Visible content, rendered |
   | `<title>`, `<meta>`, `<link>`, `<style>`, `<script>` | `<h1>`, `<p>`, `<img>`, `<div>`, `<form>` |
   | One per document | One per document |

   **[⬆ Back to Top](#table-of-contents)**

8. ### What are HTML elements?

   Elements are individual pieces of HTML markup consisting of a **start tag, optional content, and an end tag**. For example, `<p>Hello</p>` defines a paragraph element. Elements may have **attributes** that configure them (`<a href="https://example.com">`). **Void elements** (such as `<img>`, `<br>`, `<input>`) have no content and no closing tag.

   ```html
   <p class="intro">This entire line is a paragraph element.</p>
   <!-- ^start tag      ^content                          ^end tag -->
   ```

   **[⬆ Back to Top](#table-of-contents)**

9. ### What are HTML tags?

   Tags are the textual markers that define the **start and end** of an element. A tag consists of an opening angle bracket `<`, a tag name, optional attributes, and a closing angle bracket `>`. Closing tags start with `</`. For example, `<strong>` is an opening tag and `</strong>` is a closing tag. Tags themselves are not visible — they instruct the browser on structure and semantics.

   **[⬆ Back to Top](#table-of-contents)**

10. ### What are HTML attributes?

    Attributes provide **additional information** about elements. They appear inside the start tag as name–value pairs (e.g., `href="/about"`). **Global attributes** such as `class`, `id`, `style`, and `data-*` may be applied to most elements, while some attributes are specific to certain tags (`src` on `<img>`, `for` on `<label>`).

    ```html
    <img src="logo.png" alt="Company logo" width="200" height="80">
    <button type="submit" disabled data-action="save">Save</button>
    ```

    **[⬆ Back to Top](#table-of-contents)**

11. ### What is the difference between an element and a tag?

    A **tag** is the marker that begins or ends an element, whereas an **element** refers to the entire structure (opening tag + content + closing tag). For example, `<p>` is a tag; `<p>Hello</p>` is a paragraph element. In short: tags are the syntax markers, elements are the complete logical units they delimit.

    **[⬆ Back to Top](#table-of-contents)**

12. ### What are void elements in HTML?

    **Void elements** (also called empty or self-closing elements) have **no content and therefore no closing tag**. Examples include `<br>`, `<img>`, `<hr>`, `<meta>`, `<link>`, and `<input>`. In HTML (unlike XHTML), you write `<br>` rather than `<br />` — though the trailing slash is tolerated and ignored.

    ```html
    <img src="photo.jpg" alt="A photo">
    <br>
    <input type="text" name="username">
    <hr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

13. ### What are semantic elements in HTML?

    **Semantic elements** give meaning to content beyond simple presentation — they describe their *purpose* to both browsers and assistive technologies. Examples include `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<figcaption>`, `<footer>`, and `<time>`. Compare this with non-semantic containers like `<div>` and `<span>`, which carry no inherent meaning.

    ```html
    <article>
      <header><h2>Blog Post Title</h2></header>
      <p>Post content...</p>
      <footer><time datetime="2025-01-15">Jan 15, 2025</time></footer>
    </article>
    ```

    **[⬆ Back to Top](#table-of-contents)**

14. ### What is the difference between block-level and inline elements?

    | | Block-level | Inline |
    | --- | --- | --- |
    | **Line behaviour** | Starts on a new line | Stays in the flow |
    | **Width** | Takes full available width | Only as wide as content |
    | **Can contain** | Block and inline elements | Only inline elements/text |
    | **Examples** | `<div>`, `<p>`, `<section>`, `<article>`, `<h1>` | `<span>`, `<a>`, `<strong>`, `<em>`, `<img>` |
    | **Box model** | Respects width/height, full margins | Ignores width/height; vertical margins limited |

    Understanding this distinction is fundamental to managing layout and styling. Note that CSS `display` can override the default behavior (e.g., `display: inline-block`).

    **[⬆ Back to Top](#table-of-contents)**

15. ### What happens if HTML tags are not closed properly?

    Browsers use **error-tolerant parsing** and will attempt to infer missing closing tags, but the resulting DOM may not match your intent. Unclosed tags can lead to **broken layouts, unexpected nesting, and accessibility issues**. XHTML parsers are strict and will refuse to render invalid markup entirely. Always close elements properly (unless the element is void).

    ```html
    <!-- Problematic: unclosed <p> -->
    <p>First paragraph
    <p>Second paragraph
    <!-- Browser auto-closes the first <p>, but nesting intentions can break -->

    <!-- Correct -->
    <p>First paragraph</p>
    <p>Second paragraph</p>
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Text Formatting

16. ### What is the difference between `<b>` and `<strong>`?

    The `<b>` element represents text that should be **stylistically offset without conveying extra importance** — it's purely presentational (bold). The `<strong>` element indicates **strong importance, seriousness, or urgency**. Screen readers may emphasise `<strong>` with a change in voice or pitch, while `<b>` carries no semantic weight.

    ```html
    <p><strong>Warning:</strong> this action cannot be undone.</p>  <!-- semantic importance -->
    <p>The <b>keyword</b> is highlighted purely for visual offset.</p>  <!-- presentational -->
    ```

    Best practice: use `<strong>` to convey meaning and CSS to control styling; avoid `<b>` for emphasis.

    **[⬆ Back to Top](#table-of-contents)**

17. ### What is the difference between `<i>` and `<em>`?

    The `<i>` element is for text **set off from normal text** for reasons such as technical terms, foreign words, or titles — without added emphasis. `<em>` indicates **stress emphasis** that changes the meaning of a sentence. Screen readers emphasise `<em>` by changing tone, whereas `<i>` is simply italic.

    ```html
    <p>The term <i>schadenfreude</i> comes from German.</p>  <!-- offset, no emphasis -->
    <p>You <em>must</em> save before closing.</p>  <!-- stress emphasis -->
    ```

    Prefer `<em>` when emphasising meaning; use CSS classes for purely stylistic italics.

    **[⬆ Back to Top](#table-of-contents)**

18. ### What is the use of the `<mark>` tag?

    `<mark>` **highlights text for reference**, as if marked with a highlighter pen. It's useful for indicating search-result matches or drawing attention to part of a passage. The default style is a yellow background, customisable with CSS.

    ```html
    <p>Search results for <mark>accessibility</mark> in the document.</p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

19. ### What is the use of the `<small>` tag?

    `<small>` represents **side comments, fine print, or legal text** (copyright, disclaimers). Browsers render the text smaller by default. It carries semantic meaning ("small print"), not just a size reduction, so it should be used sparingly for secondary content.

    ```html
    <p>Total: $49.99 <small>(excludes tax and shipping)</small></p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

20. ### What is the use of the `<del>` tag?

    `<del>` represents text that has been **removed/deleted** from the document. It renders with a strikethrough by default. When paired with `<ins>`, it can show document revisions. The optional `datetime` and `cite` attributes can record when and why the change occurred.

    ```html
    <p>Price: <del datetime="2025-01-01">$99</del> <ins>$79</ins></p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

21. ### What is the use of the `<ins>` tag?

    `<ins>` denotes **inserted text**. Browsers typically underline the inserted content. When comparing revisions, using `<del>` and `<ins>` together conveys changes semantically — useful for changelogs, edited articles, or legal documents.

    ```html
    <p>The meeting is on <del>Monday</del> <ins>Tuesday</ins>.</p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

22. ### What is the difference between `<sub>` and `<sup>`?

    `<sub>` marks text as **subscript** (below the baseline), while `<sup>` marks text as **superscript** (above the baseline). They are used for chemical formulas, footnotes, and mathematical expressions.

    ```html
    <p>Water is H<sub>2</sub>O.</p>
    <p>E = mc<sup>2</sup></p>
    <p>See the note.<sup><a href="#fn1">1</a></sup></p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

23. ### What is the use of the `<pre>` tag?

    `<pre>` **preserves whitespace and line breaks** exactly as written in the source and displays content in a fixed-width (monospace) font. It is ideal for code snippets, ASCII art, or pre-formatted text. Unlike `<code>`, `<pre>` maintains formatting; you commonly nest `<code>` inside `<pre>` for block code with proper semantics.

    ```html
    <pre><code>function greet(name) {
        return "Hello, " + name;
    }</code></pre>
    ```

    **[⬆ Back to Top](#table-of-contents)**

24. ### What is the use of the `<code>` tag?

    `<code>` marks a **fragment of computer code**, displayed in a monospaced font. Use it for inline code (`<code>console.log()</code>`) or within `<pre>` for block code. Related elements: `<kbd>` for user keyboard input and `<samp>` for program output.

    ```html
    <p>Run <code>npm install</code> to install dependencies.</p>
    <p>Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.</p>
    <p>The program prints <samp>Hello World</samp>.</p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

25. ### What is the use of the `<blockquote>` tag?

    `<blockquote>` is used for **long, block-level quotations**. Browsers indent the block by default. The `cite` attribute can specify a source URL. For short inline quotes, use `<q>` instead.

    ```html
    <blockquote cite="https://example.com/speech">
      <p>The only way to do great work is to love what you do.</p>
    </blockquote>
    ```

    **[⬆ Back to Top](#table-of-contents)**

26. ### What is the use of the `<q>` tag?

    `<q>` defines **short inline quotations**. Browsers typically insert quotation marks around the content automatically. Use the `cite` attribute to indicate the source.

    ```html
    <p>She said <q cite="https://example.com">accessibility matters</q> in her talk.</p>
    ```

    **[⬆ Back to Top](#table-of-contents)**

27. ### What is the difference between `<br>` and `<hr>`?

    `<br>` inserts a **line break** within text/a paragraph (a void element), used for single breaks like addresses or poetry. `<hr>` inserts a **horizontal rule** representing a thematic break between sections. Both are void elements.

    ```html
    <p>123 Main Street<br>Springfield, IL 62701</p>
    <hr>
    <p>A new thematic section begins here.</p>
    ```

    Use CSS (margins/padding) rather than multiple `<br>` tags for layout spacing.

    **[⬆ Back to Top](#table-of-contents)**

28. ### What is the use of heading tags from `<h1>` to `<h6>`?

    Heading tags define the **hierarchical structure** of a document. `<h1>` is the most important (often the page title), descending to `<h6>` as the least important. Search engines and assistive technologies use headings to understand the content outline. Best practice: use headings in order and don't skip levels for styling reasons.

    ```html
    <h1>Cooking Guide</h1>
      <h2>Appetizers</h2>
        <h3>Soups</h3>
        <h3>Salads</h3>
      <h2>Main Courses</h2>
    ```

    **[⬆ Back to Top](#table-of-contents)**

29. ### How many `<h1>` tags should a page ideally have?

    A page should generally have **one `<h1>`** representing the primary topic, with `<h2>`–`<h6>` for subsections. While the HTML5 outline algorithm technically permits multiple `<h1>`s within sectioning elements, browsers and screen readers never reliably implemented it, so a **single `<h1>`** remains the safest, most accessible and SEO-friendly choice.

    **[⬆ Back to Top](#table-of-contents)**

30. ### Why is heading hierarchy important?

    A logical heading hierarchy benefits both **accessibility and SEO**. Screen reader users navigate by jumping between headings; a correct hierarchy ensures the spoken outline matches the visual structure. Search engines use heading structure to determine the relevance and organisation of content. Skipping levels (e.g., `<h1>` straight to `<h4>`) breaks the outline and confuses assistive technology.

    **[⬆ Back to Top](#table-of-contents)**


## Links and Navigation

31. ### What is the use of the `<a>` tag?

    The `<a>` element (anchor) creates a **hyperlink** to another resource. Its `href` attribute specifies the destination — an absolute URL, relative URL, fragment identifier, or protocol like `mailto:` / `tel:`. The link text should describe the destination.

    ```html
    <a href="https://example.com">Visit Example</a>
    <a href="/about">About Us</a>
    <a href="#section2">Jump to Section 2</a>
    ```

    **[⬆ Back to Top](#table-of-contents)**

32. ### What is the href attribute?

    `href` (hypertext reference) defines the **target** of an anchor or `<link>`. It can be:

    | Type | Example |
    | --- | --- |
    | Absolute URL | `https://example.com/page` |
    | Relative URL | `/about` or `../images/logo.png` |
    | Fragment | `#section1` |
    | Email | `mailto:user@example.com` |
    | Phone | `tel:+18005551234` |

    **[⬆ Back to Top](#table-of-contents)**

33. ### What is the difference between absolute and relative URLs?

    An **absolute URL** includes the scheme (`https://`), domain, and path — always pointing to the same resource regardless of the current page's location. A **relative URL** omits the scheme and domain and is resolved relative to the current document. Relative URLs are convenient within a site because they remain valid when moving between environments (dev/staging/prod).

    ```html
    <a href="https://example.com/docs/intro">Absolute</a>
    <a href="docs/intro">Relative (resolved against current path)</a>
    ```

    **[⬆ Back to Top](#table-of-contents)**

34. ### What is the use of target="_blank"?

    Adding `target="_blank"` to an `<a>` element instructs the browser to open the link in a **new browsing context** (new tab or window). For security, always pair it with `rel="noopener noreferrer"`.

    ```html
    <a href="https://example.com" target="_blank" rel="noopener noreferrer">Open in new tab</a>
    ```

    **[⬆ Back to Top](#table-of-contents)**

35. ### What is the security risk of target="_blank"?

    Opening a link in a new tab traditionally gives the new page access to the originating window via the `window.opener` property. A malicious destination page could exploit this to **redirect your original page to a phishing site** (a "tabnabbing" attack) or probe it. Adding `rel="noopener noreferrer"` severs this connection. (Modern browsers now imply `noopener` for `target="_blank"`, but specifying it explicitly is still best practice for older browser support.)

    **[⬆ Back to Top](#table-of-contents)**

36. ### What is the use of rel="noopener noreferrer"?

    - **`rel="noopener"`** prevents the new page from accessing the originating page via `window.opener`, improving security and performance.
    - **`rel="noreferrer"`** additionally instructs the browser **not to send the `Referer` header**, hiding where the user came from.

    Use both together when using `target="_blank"`.

    ```html
    <a href="https://external.com" target="_blank" rel="noopener noreferrer">External link</a>
    ```

    **[⬆ Back to Top](#table-of-contents)**

37. ### How do you create an email link in HTML?

    Use the `mailto:` protocol in `href`. You can pre-fill subject and body via query parameters:

    ```html
    <a href="mailto:info@example.com">Email us</a>
    <a href="mailto:info@example.com?subject=Hello&body=I%20have%20a%20question">
      Email with prefilled subject
    </a>
    ```

    **[⬆ Back to Top](#table-of-contents)**

38. ### How do you create a telephone link in HTML?

    Use the `tel:` protocol. On mobile devices, tapping the link initiates a phone call:

    ```html
    <a href="tel:+18005551234">Call us: (800) 555-1234</a>
    ```

    Always include the country code (`+1`) for international compatibility.

    **[⬆ Back to Top](#table-of-contents)**

39. ### How do you create an anchor link within the same page?

    Add an `id` to the target element and link to it with a `#` fragment identifier:

    ```html
    <h2 id="overview">Overview</h2>
    <!-- elsewhere on the page -->
    <a href="#overview">Jump to overview</a>
    ```

    Clicking the link scrolls to the element with `id="overview"`. This is exactly how the Table of Contents in this document works.

    **[⬆ Back to Top](#table-of-contents)**

40. ### What is the difference between navigation links and normal links?

    **Navigation links** are typically grouped in a `<nav>` container and form part of the site's main navigation. They act as **landmarks** for screen reader users and are often styled as menus. **Normal links** can appear anywhere in content and may point to external resources, documents, or page sections. The distinction is semantic and contextual, not technical — both use `<a>`.

    **[⬆ Back to Top](#table-of-contents)**

41. ### What is the use of the `<nav>` tag?

    `<nav>` defines a block of **major navigational links**, helping assistive technologies identify the navigation region. A page can have multiple `<nav>` elements (e.g., main menu and breadcrumb trail). Don't wrap *every* group of links in `<nav>` — reserve it for primary navigation clusters.

    ```html
    <nav aria-label="Main navigation">
      <ul>
        <li><a href="/">Home</a></li>
        <li><a href="/products">Products</a></li>
        <li><a href="/contact">Contact</a></li>
      </ul>
    </nav>
    ```

    **[⬆ Back to Top](#table-of-contents)**

42. ### How do breadcrumbs help in HTML navigation?

    Breadcrumbs are a **secondary navigation aid** showing the user's current location within a site hierarchy, typically an ordered list of links. They help users understand depth and navigate back to higher levels. They also support SEO when marked up with structured data.

    ```html
    <nav aria-label="Breadcrumb">
      <ol>
        <li><a href="/">Home</a></li>
        <li><a href="/electronics">Electronics</a></li>
        <li aria-current="page">Laptops</li>
      </ol>
    </nav>
    ```

    **[⬆ Back to Top](#table-of-contents)**

43. ### What is a skip link?

    A **skip link** is an anchor that lets keyboard and screen reader users **bypass repetitive content** (like navigation) and jump directly to the main content. It is usually the first focusable element, visually hidden until focused:

    ```html
    <a href="#main" class="skip-link">Skip to main content</a>
    ...
    <main id="main">...</main>
    ```

    ```css
    .skip-link { position: absolute; left: -9999px; }
    .skip-link:focus { left: 0; top: 0; }  /* visible on keyboard focus */
    ```

    **[⬆ Back to Top](#table-of-contents)**

44. ### Why are skip links important for accessibility?

    Without a skip link, keyboard and screen reader users must **tab through every navigation link** before reaching the main content on every page. A skip link lets them jump straight there, dramatically improving usability and helping satisfy **WCAG 2.4.1 (Bypass Blocks)**.

    **[⬆ Back to Top](#table-of-contents)**

45. ### How do you make links accessible?

    - Use **descriptive link text** that conveys the destination (avoid "click here" or "read more").
    - Ensure sufficient **color contrast** and provide visible **focus styles** for keyboard users.
    - Add `aria-label` or `aria-labelledby` for **icon-only** links with no visible text.
    - Use `rel="noopener noreferrer"` when opening new tabs.
    - Indicate when a link opens in a new tab or downloads a file.

    ```html
    <!-- Icon-only link with accessible name -->
    <a href="/settings" aria-label="Settings"><svg>...</svg></a>
    <!-- Descriptive text -->
    <a href="/annual-report.pdf">Download 2025 Annual Report (PDF, 2 MB)</a>
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Images and Media

46. ### What is the use of the `<img>` tag?

    `<img>` **embeds images** into a page. It's a void element requiring a `src` attribute (image URL) and an `alt` attribute (alternative text for accessibility and SEO). Specifying `width` and `height` (or CSS dimensions) helps the browser reserve space and **avoid layout shifts** (CLS).

    ```html
    <img src="/images/team.jpg" alt="Our engineering team at the 2025 offsite"
         width="800" height="600" loading="lazy">
    ```

    **[⬆ Back to Top](#table-of-contents)**

47. ### What is the purpose of the alt attribute?

    `alt` provides **alternative text** describing the image's content or function. Screen readers read it aloud to visually impaired users, search engines index it, and it displays if the image fails to load. For purely decorative images, use `alt=""` (empty). Never omit the attribute entirely — that signals the image may be meaningful but undescribed.

    **[⬆ Back to Top](#table-of-contents)**

48. ### What should be written in alt text?

    Describe the image's **purpose succinctly**. If it conveys information, summarise that information. For decorative images, use `alt=""`. Avoid phrases like "picture of" or "image of" — screen readers already announce the element type.

    ```html
    <img src="chart.png" alt="Bar chart showing revenue doubling from 2023 to 2025">
    <img src="divider.png" alt="">  <!-- decorative -->
    ```

    **[⬆ Back to Top](#table-of-contents)**

49. ### When should alt="" be used?

    Use an **empty `alt=""`** when the image is **purely decorative** or adds no information (spacers, background flourishes, icons next to descriptive text). This tells screen readers to **skip** the image entirely. You may pair it with `role="presentation"` or `aria-hidden="true"` for extra certainty.

    ```html
    <img src="decorative-swirl.png" alt="" role="presentation">
    ```

    **[⬆ Back to Top](#table-of-contents)**

50. ### What is the difference between src and srcset?

    `src` provides a **single** image URL. `srcset` provides a **list of image candidates** with descriptors (width `w` or pixel-density `x`) so the browser picks the best one for the device. Combined with `sizes`, `srcset` enables **responsive images**.

    ```html
    <img src="small.jpg"
         srcset="small.jpg 480w, medium.jpg 800w, large.jpg 1200w"
         sizes="(max-width: 600px) 480px, 800px"
         alt="Responsive landscape photo">
    ```

    **[⬆ Back to Top](#table-of-contents)**

51. ### What is the use of the `<picture>` element?

    `<picture>` lets you specify **multiple source images** for different conditions. It contains one or more `<source>` elements (with `srcset` and `media`/`type`) and ends with an `<img>` fallback. The browser selects the first matching `<source>`. It's used for **art direction** (different crops per screen size) and **modern formats** (WebP/AVIF with JPEG fallback).

    ```html
    <picture>
      <source srcset="hero.avif" type="image/avif">
      <source srcset="hero.webp" type="image/webp">
      <source media="(max-width: 600px)" srcset="hero-mobile.jpg">
      <img src="hero.jpg" alt="Mountain landscape at sunrise">
    </picture>
    ```

    **[⬆ Back to Top](#table-of-contents)**

52. ### What is responsive image loading?

    Responsive image loading serves **different image files** depending on device size or resolution. Using `srcset` and `sizes`, the browser calculates the required width and downloads the most appropriate image — avoiding oversized downloads on small screens and improving performance and data usage.

    **[⬆ Back to Top](#table-of-contents)**

53. ### What is lazy loading in images?

    **Lazy loading** defers loading off-screen images until they approach the viewport. HTML provides the `loading` attribute on `<img>` and `<iframe>` with values `lazy` or `eager`. This reduces initial page load time and bandwidth. **Do not** lazy-load critical above-the-fold images (like the hero) — it can delay Largest Contentful Paint (LCP).

    ```html
    <img src="gallery-12.jpg" alt="Gallery image" loading="lazy" width="400" height="300">
    ```

    **[⬆ Back to Top](#table-of-contents)**

54. ### What is the use of loading="lazy"?

    `loading="lazy"` signals the browser to **defer downloading** the image or iframe until it's near the viewport. It improves performance on image-heavy pages. Always specify `width` and `height` alongside it to reserve layout space and prevent shifts as images load.

    **[⬆ Back to Top](#table-of-contents)**

55. ### What is the use of the `<figure>` tag?

    `<figure>` groups **self-contained content** like images, diagrams, code listings, or videos — along with an optional `<figcaption>`. The content is treated as a single unit that can be referenced from the main flow (and moved elsewhere, e.g., to a sidebar, without losing meaning).

    ```html
    <figure>
      <img src="diagram.png" alt="System architecture diagram">
      <figcaption>Figure 1: High-level system architecture.</figcaption>
    </figure>
    ```

    **[⬆ Back to Top](#table-of-contents)**

56. ### What is the use of the `<figcaption>` tag?

    `<figcaption>` provides a **caption or legend** for the content inside a `<figure>`. It should be the **first or last child** of the `<figure>`. It programmatically associates the caption with the figure for accessibility.

    ```html
    <figure>
      <pre><code>console.log("Hello");</code></pre>
      <figcaption>Listing 1: A simple console log.</figcaption>
    </figure>
    ```

    **[⬆ Back to Top](#table-of-contents)**

57. ### What image formats are commonly used on the web?

    | Format | Type | Best For |
    | --- | --- | --- |
    | **JPEG** | Lossy raster | Photographs |
    | **PNG** | Lossless raster | Logos, sharp edges, transparency |
    | **SVG** | Vector | Icons, illustrations, logos (scalable) |
    | **GIF** | Raster | Simple animations, limited palette |
    | **WebP** | Modern raster | Smaller files than JPEG/PNG, transparency + animation |
    | **AVIF** | Modern raster | Best compression, newer browser support |

    Choose the format based on content type and browser support requirements.

    **[⬆ Back to Top](#table-of-contents)**

58. ### What is the difference between PNG, JPEG, SVG and WebP?

    - **PNG** — Lossless compression; supports transparency; best for logos and images with sharp edges. Larger files than JPEG for photos.
    - **JPEG** — Lossy compression; small file size; suited for photographs; **no transparency**.
    - **SVG** — XML-based **vector** graphics; resolution-independent (scales without quality loss); styleable with CSS; best for icons and illustrations.
    - **WebP** — Modern format by Google; supports both lossy and lossless plus transparency and animation; **smaller** than JPEG/PNG; not supported in very old browsers.

    **[⬆ Back to Top](#table-of-contents)**

59. ### Why is SVG useful in HTML?

    **SVG (Scalable Vector Graphics)** is **resolution-independent** — it scales to any size without losing quality, making it perfect for responsive and high-DPI (Retina) displays. It can be **styled with CSS and scripted with JavaScript**, supports accessibility attributes, and often produces smaller files than raster formats for simple graphics like icons and logos.

    **[⬆ Back to Top](#table-of-contents)**

60. ### How do you embed an SVG in HTML?

    There are several methods, each with trade-offs:

    ```html
    <!-- 1. Inline: allows CSS styling and scripting; increases HTML size -->
    <svg viewBox="0 0 100 100"><circle cx="50" cy="50" r="40" fill="teal"/></svg>

    <!-- 2. <img>: simple, cacheable; cannot style internals with page CSS -->
    <img src="icon.svg" alt="Settings icon">

    <!-- 3. <object>: separate document context -->
    <object data="icon.svg" type="image/svg+xml"></object>

    <!-- 4. CSS background -->
    <!-- .logo { background-image: url('logo.svg'); } -->
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Audio and Video

61. ### What is the use of the `<audio>` tag?

    `<audio>` embeds **sound content**. It supports nested `<source>` elements for multiple formats and attributes like `controls`, `autoplay`, `loop`, `muted`, and `preload`. Without `controls`, the player is invisible, so you must provide your own interface via JavaScript.

    ```html
    <audio controls preload="metadata">
      <source src="podcast.mp3" type="audio/mpeg">
      <source src="podcast.ogg" type="audio/ogg">
      Your browser does not support the audio element.
    </audio>
    ```

    **[⬆ Back to Top](#table-of-contents)**

62. ### What is the use of the `<video>` tag?

    `<video>` embeds **video files**. Like `<audio>`, it supports `<source>` elements for different formats (MP4, WebM, Ogg) and attributes such as `controls`, `autoplay`, `muted`, `loop`, and `poster` (an image shown before playback).

    ```html
    <video controls width="640" poster="thumbnail.jpg">
      <source src="movie.mp4" type="video/mp4">
      <source src="movie.webm" type="video/webm">
      <track kind="captions" src="captions.vtt" srclang="en" label="English">
      Your browser does not support the video element.
    </video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

63. ### What is the use of the controls attribute?

    `controls` is a **Boolean attribute** that makes the browser display default playback controls (play/pause, seek bar, volume, fullscreen). Without it, there is no visible UI and you'd need to build custom controls with JavaScript via the media element's API (`.play()`, `.pause()`, `.currentTime`).

    **[⬆ Back to Top](#table-of-contents)**

64. ### What is the use of the autoplay attribute?

    `autoplay` tells the browser to **start playing automatically** when ready. Most browsers **block autoplay with sound**; adding `muted` (and `playsinline` on mobile) allows silent autoplay. Use sparingly — autoplay can frustrate users and consume data.

    ```html
    <video autoplay muted playsinline loop>
      <source src="background.mp4" type="video/mp4">
    </video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

65. ### Why is autoplay often blocked by browsers?

    Autoplaying media — especially **with sound** — is intrusive, consumes bandwidth, and drains battery. Browser vendors restrict it to protect user experience, typically requiring **prior user interaction** before audio can play. Muted video autoplay is generally permitted because it's less disruptive.

    **[⬆ Back to Top](#table-of-contents)**

66. ### What is the use of the muted attribute?

    `muted` **mutes the audio track** by default. Its primary practical use is enabling video **autoplay** to comply with browser autoplay policies. Users (or scripts) can unmute via interaction.

    ```html
    <video autoplay muted loop><source src="hero.mp4" type="video/mp4"></video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

67. ### What is the use of the poster attribute in video?

    `poster` specifies an **image to display before** the video plays (or while it loads). Without a poster, the browser may show the first frame, which can be blank or unappealing.

    ```html
    <video controls poster="/images/video-cover.jpg">
      <source src="intro.mp4" type="video/mp4">
    </video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

68. ### What is the use of the `<source>` tag?

    `<source>` is used inside `<audio>`, `<video>`, or `<picture>`. For media, each `<source>` provides a **different format** (e.g., MP4 vs WebM); the browser picks the **first compatible** one. For `<picture>`, it specifies different formats or media conditions.

    ```html
    <video controls>
      <source src="clip.webm" type="video/webm">
      <source src="clip.mp4" type="video/mp4">
    </video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

69. ### Why should multiple media formats be provided?

    Different browsers support different **codecs**. For example, Safari historically supports H.264 MP4 but not WebM, while Firefox favors WebM. Providing multiple `<source>` formats ensures your media plays across all browsers — the browser downloads only the first one it can decode.

    **[⬆ Back to Top](#table-of-contents)**

70. ### What is the use of the `<track>` tag?

    `<track>` adds **timed text tracks** to audio or video. Its `kind` attribute can be:

    | `kind` | Purpose |
    | --- | --- |
    | `subtitles` | Translated dialogue |
    | `captions` | Dialogue + sound effects (for deaf/HoH users) |
    | `descriptions` | Audio descriptions for visually impaired users |
    | `chapters` | Chapter navigation titles |
    | `metadata` | Data for scripts (not displayed) |

    ```html
    <track kind="captions" src="en.vtt" srclang="en" label="English" default>
    ```

    **[⬆ Back to Top](#table-of-contents)**

71. ### What are captions in video?

    **Captions** provide a textual representation of **all audible content** — spoken dialogue *and* important sound effects (e.g., "[door slams]") — for users who are deaf or hard of hearing. They're typically stored in **WebVTT** files and loaded via `<track kind="captions">`.

    **[⬆ Back to Top](#table-of-contents)**

72. ### What are subtitles in video?

    **Subtitles** provide a **translation of dialogue** into another language, assuming the viewer can hear non-speech audio. They generally exclude sound effects. Loaded via `<track kind="subtitles">`.

    **[⬆ Back to Top](#table-of-contents)**

73. ### What is the difference between captions and subtitles?

    | | Captions | Subtitles |
    | --- | --- | --- |
    | **Content** | All audio (speech + sound effects + music) | Spoken dialogue only |
    | **Audience** | Deaf / hard-of-hearing users | Users who don't speak the audio's language |
    | **Assumes hearing?** | No | Yes |
    | **`kind` value** | `captions` | `subtitles` |

    **[⬆ Back to Top](#table-of-contents)**

74. ### How do you make videos accessible?

    - Provide **captions** (for dialogue + sound effects) and **audio descriptions** (for visual content).
    - Ensure controls are **keyboard-accessible** and have accessible labels.
    - **Avoid autoplay with sound.**
    - Offer a **transcript** for full content access.
    - Supply **fallback content** for unsupported browsers.

    ```html
    <video controls>
      <source src="lecture.mp4" type="video/mp4">
      <track kind="captions" src="lecture-en.vtt" srclang="en" label="English" default>
      <track kind="descriptions" src="lecture-desc.vtt" srclang="en" label="Descriptions">
    </video>
    ```

    **[⬆ Back to Top](#table-of-contents)**

75. ### What are common performance concerns with HTML media?

    Large media files increase load time and data usage. Mitigations:

    - **Compress** and choose efficient formats/codecs (WebM/AV1, H.265).
    - **Lazy-load** non-critical media.
    - Use **streaming** (HLS/DASH) for long videos instead of a single download.
    - Provide **responsive resolutions** (720p/1080p) and let users select quality.
    - Use `preload="metadata"` or `preload="none"` to avoid downloading entire files upfront.

    **[⬆ Back to Top](#table-of-contents)**


## Lists

76. ### What is the use of the `<ul>` tag?

    `<ul>` defines an **unordered list** — a collection of items where order doesn't matter, displayed with bullets by default. Each item is wrapped in `<li>`.

    ```html
    <ul>
      <li>Apples</li>
      <li>Bananas</li>
      <li>Cherries</li>
    </ul>
    ```

    **[⬆ Back to Top](#table-of-contents)**

77. ### What is the use of the `<ol>` tag?

    `<ol>` defines an **ordered list** — a sequence where order matters, displayed with numbers or letters. The `type` attribute controls the marker (`1`, `A`, `a`, `I`, `i`).

    ```html
    <ol type="1">
      <li>Preheat the oven</li>
      <li>Mix the ingredients</li>
      <li>Bake for 30 minutes</li>
    </ol>
    ```

    **[⬆ Back to Top](#table-of-contents)**

78. ### What is the use of the `<li>` tag?

    `<li>` represents a **list item** inside `<ul>`, `<ol>`, or `<menu>`. It can contain any block or inline content, including nested lists.

    ```html
    <ul>
      <li>A simple item</li>
      <li>An item with <strong>rich</strong> content and a <a href="#">link</a></li>
    </ul>
    ```

    **[⬆ Back to Top](#table-of-contents)**

79. ### What is the use of the `<dl>` tag?

    `<dl>` defines a **description list** (formerly "definition list") — pairs of terms and descriptions using `<dt>` (term) and `<dd>` (description). Useful for glossaries, metadata, and key–value pairs.

    ```html
    <dl>
      <dt>HTML</dt>
      <dd>The markup language for web pages.</dd>
      <dt>CSS</dt>
      <dd>The language for styling web pages.</dd>
    </dl>
    ```

    **[⬆ Back to Top](#table-of-contents)**

80. ### What is the use of the `<dt>` tag?

    `<dt>` marks a **term or name** in a description list. It should precede one or more `<dd>` elements that describe it. A single `<dt>` can have multiple `<dd>` descriptions and vice versa.

    **[⬆ Back to Top](#table-of-contents)**

81. ### What is the use of the `<dd>` tag?

    `<dd>` provides the **definition or description** of the preceding `<dt>`. It is indented from the term by default.

    ```html
    <dl>
      <dt>Coffee</dt>
      <dd>A hot beverage brewed from roasted beans.</dd>
      <dd>A morning ritual for many developers.</dd>
    </dl>
    ```

    **[⬆ Back to Top](#table-of-contents)**

82. ### What is the difference between ordered and unordered lists?

    | | Ordered `<ol>` | Unordered `<ul>` |
    | --- | --- | --- |
    | **Order significance** | Sequence matters | Order is irrelevant |
    | **Marker** | Numbers/letters | Bullets |
    | **Typical use** | Steps, rankings, instructions | Collections, feature lists |

    Choose based on **meaning**, not appearance — markers can be restyled with CSS regardless.

    **[⬆ Back to Top](#table-of-contents)**

83. ### How do you create nested lists in HTML?

    Nest a `<ul>` or `<ol>` **inside an `<li>`** element (not directly inside the parent list):

    ```html
    <ol>
      <li>Item 1
        <ul>
          <li>Nested item A</li>
          <li>Nested item B</li>
        </ul>
      </li>
      <li>Item 2</li>
    </ol>
    ```

    **[⬆ Back to Top](#table-of-contents)**

84. ### What is the use of the start attribute in ordered lists?

    `start` specifies the **starting number** of the first item in an `<ol>`:

    ```html
    <ol start="5">
      <li>This is item 5</li>
      <li>This is item 6</li>
    </ol>
    ```

    **[⬆ Back to Top](#table-of-contents)**

85. ### What is the use of the reversed attribute in ordered lists?

    When present, `reversed` causes numbering to **count down** rather than up:

    ```html
    <ol reversed start="3">
      <li>Third place</li>  <!-- numbered 3 -->
      <li>Second place</li> <!-- numbered 2 -->
      <li>First place</li>  <!-- numbered 1 -->
    </ol>
    ```

    Useful for countdowns or "top N" rankings displayed in reverse.

    **[⬆ Back to Top](#table-of-contents)**


## Tables

86. ### What is the use of the `<table>` tag?

    `<table>` defines **tabular data** arranged in rows and columns. It contains `<tr>` (rows), `<td>` (data cells), and `<th>` (header cells). Tables should represent **structured data**, not be used for page layout — use CSS for layout instead.

    ```html
    <table>
      <caption>Q1 Sales</caption>
      <thead>
        <tr><th scope="col">Month</th><th scope="col">Revenue</th></tr>
      </thead>
      <tbody>
        <tr><td>January</td><td>$10,000</td></tr>
        <tr><td>February</td><td>$12,500</td></tr>
      </tbody>
    </table>
    ```

    **[⬆ Back to Top](#table-of-contents)**

87. ### What is the use of the `<tr>` tag?

    `<tr>` defines a **table row**. It contains `<th>` (header cells) and/or `<td>` (data cells). Every cell in a table belongs to a `<tr>`.

    **[⬆ Back to Top](#table-of-contents)**

88. ### What is the use of the `<td>` tag?

    `<td>` defines a **data cell** within a table row. It can contain any flow content — text, images, links, even nested tables.

    ```html
    <tr><td>Product A</td><td>$25</td><td><img src="a.png" alt="Product A"></td></tr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

89. ### What is the use of the `<th>` tag?

    `<th>` defines a **header cell**. Screen readers announce header cells to provide context for data cells, and browsers render them bold and centred by default. Use the `scope` attribute to indicate whether the header applies to a `row`, `col`, `rowgroup`, or `colgroup`.

    ```html
    <tr><th scope="col">Name</th><th scope="col">Age</th></tr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

90. ### What is the difference between `<td>` and `<th>`?

    | | `<td>` | `<th>` |
    | --- | --- | --- |
    | **Purpose** | Data cell | Header cell |
    | **Default style** | Normal, left-aligned | Bold, centred |
    | **Screen readers** | Read as data | Announced as headers for associated cells |
    | **`scope` attribute** | No | Yes (`row`/`col`/`rowgroup`/`colgroup`) |
    | **`abbr` attribute** | No | Yes (abbreviated label) |

    **[⬆ Back to Top](#table-of-contents)**

91. ### What is the use of the `<thead>` tag?

    `<thead>` groups the **header row(s)** of a table. Combined with `<tbody>` and `<tfoot>`, it improves semantics and lets browsers **repeat headers** when printing multi-page tables.

    **[⬆ Back to Top](#table-of-contents)**

92. ### What is the use of the `<tbody>` tag?

    `<tbody>` groups the **body (data) rows**. It can be omitted in simple tables (browsers insert it implicitly), but explicit markup improves semantics and enables independent scrolling/styling of the body.

    **[⬆ Back to Top](#table-of-contents)**

93. ### What is the use of the `<tfoot>` tag?

    `<tfoot>` groups **footer rows**, often summaries or totals. When printing, browsers can repeat the footer at the bottom of each page.

    ```html
    <tfoot>
      <tr><th scope="row">Total</th><td>$22,500</td></tr>
    </tfoot>
    ```

    **[⬆ Back to Top](#table-of-contents)**

94. ### What is the use of the `<caption>` tag?

    `<caption>` provides a **title or description** for the table. It must be the **first child** of `<table>` and helps screen readers identify the table's purpose before reading its data.

    ```html
    <table>
      <caption>Monthly Expenses for 2025</caption>
      ...
    </table>
    ```

    **[⬆ Back to Top](#table-of-contents)**

95. ### What is the use of colspan?

    `colspan` on `<td>` or `<th>` makes a cell **span multiple columns horizontally**:

    ```html
    <tr><td colspan="3">This cell spans three columns</td></tr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

96. ### What is the use of rowspan?

    `rowspan` on `<td>` or `<th>` makes a cell **span multiple rows vertically**:

    ```html
    <tr>
      <td rowspan="2">Spans two rows</td>
      <td>Row 1, Col 2</td>
    </tr>
    <tr>
      <td>Row 2, Col 2</td>
    </tr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

97. ### What is the use of the scope attribute?

    `scope` helps screen readers **associate header cells with the correct row or column**. Valid values: `col`, `row`, `colgroup`, `rowgroup`. Use `scope="col"` for column headers and `scope="row"` for row headers.

    ```html
    <tr><th scope="col">Year</th><th scope="col">Sales</th></tr>
    <tr><th scope="row">2025</th><td>$50,000</td></tr>
    ```

    **[⬆ Back to Top](#table-of-contents)**

98. ### How do you make tables accessible?

    - Provide a `<caption>` describing the table.
    - Use `<th>` with appropriate `scope` for all headers.
    - **Never use tables for layout.**
    - For complex tables, associate cells with headers via `headers`/`id` or add a summary via `aria-describedby`.
    - Ensure sufficient contrast and logical reading order.

    **[⬆ Back to Top](#table-of-contents)**

99. ### When should tables be avoided?

    Avoid tables for **layout purposes** — use CSS (Flexbox/Grid) instead. Use tables **only** for genuinely tabular data (schedules, datasets, comparisons) that fits a row–column structure. Layout tables harm accessibility and make responsive design difficult.

    **[⬆ Back to Top](#table-of-contents)**

100. ### What is the difference between layout tables and data tables?

     A **data table** presents structured data and requires semantic markup (`<th>`, `<caption>`, `scope`). A **layout table** misuses `<table>` to position content visually — an outdated practice that should be replaced by CSS Grid/Flexbox. Layout tables confuse assistive technologies (which announce non-existent "data relationships") and hinder responsive design.

     **[⬆ Back to Top](#table-of-contents)**


## Forms Basics

101. ### What is the use of the `<form>` tag?

     `<form>` encloses **form controls** that collect user input. It can specify `action` (where to send data) and `method` (HTTP verb), plus attributes like `novalidate`, `autocomplete`, and `enctype`. Forms can also be submitted via JavaScript using the `FormData` object and the Fetch API.

     ```html
     <form action="/submit" method="post" autocomplete="on">
       <label for="email">Email</label>
       <input type="email" id="email" name="email" required>
       <button type="submit">Subscribe</button>
     </form>
     ```

     **[⬆ Back to Top](#table-of-contents)**

102. ### What is the use of the action attribute?

     `action` defines the **URL where form data is submitted**. It can be relative or absolute. When omitted, the form submits to the current page's URL.

     ```html
     <form action="https://api.example.com/contact" method="post">...</form>
     ```

     **[⬆ Back to Top](#table-of-contents)**

103. ### What is the use of the method attribute?

     `method` specifies the **HTTP method** for submission — usually `GET` or `POST` (other verbs like `PUT`/`DELETE` require JavaScript). `GET` appends data to the URL (visible, cached, length-limited). `POST` sends data in the request body (hidden from URL, not cached). Use `POST` for sensitive or large data.

     **[⬆ Back to Top](#table-of-contents)**

104. ### What is the difference between GET and POST in forms?

     | | GET | POST |
     | --- | --- | --- |
     | **Data location** | Appended to URL (query string) | In the request body |
     | **Visibility** | Visible in URL/history | Not shown in URL |
     | **Caching** | Can be cached/bookmarked | Not cached |
     | **Size limit** | ~2 KB (URL length) | Effectively unlimited |
     | **Use case** | Searches, idempotent reads | Creating/updating, sensitive data |
     | **Idempotent?** | Yes | No (typically) |

     **[⬆ Back to Top](#table-of-contents)**

105. ### What is the use of the `<input>` tag?

     `<input>` defines an **input control** within a form. Its behavior is set via the `type` attribute (`text`, `email`, `number`, `date`, `checkbox`, etc.). It's a **void element**. Attributes like `name`, `id`, `placeholder`, `required`, and `readonly` configure it.

     ```html
     <input type="text" id="username" name="username" placeholder="Enter username" required>
     ```

     **[⬆ Back to Top](#table-of-contents)**

106. ### What is the use of the `<label>` tag?

     `<label>` **associates text with a form control**. Clicking the label focuses/activates its control, improving usability and accessibility. Associate it either by wrapping the control or via the `for` attribute referencing the control's `id`.

     ```html
     <!-- Method 1: wrapping -->
     <label>First Name <input type="text" name="fname"></label>

     <!-- Method 2: for/id (preferred) -->
     <label for="lname">Last Name</label>
     <input type="text" id="lname" name="lname">
     ```

     **[⬆ Back to Top](#table-of-contents)**

107. ### Why should every input have a label?

     Labels provide **context** and are announced by screen readers, so users know what each field expects. Clicking a label also focuses its control, enlarging the clickable target (helpful for checkboxes/radios). **Placeholders are not substitutes** — they vanish on input and aren't reliably announced by assistive technology.

     **[⬆ Back to Top](#table-of-contents)**

108. ### What is the use of the for attribute in `<label>`?

     The `for` attribute holds the **`id` of the control** the label describes. When clicked, the browser focuses/activates the associated control. This is the preferred method when the label doesn't wrap the control.

     ```html
     <label for="agree">I accept the terms</label>
     <input type="checkbox" id="agree" name="agree">
     ```

     **[⬆ Back to Top](#table-of-contents)**

109. ### What is the use of the id attribute in form controls?

     `id` **uniquely identifies** a control in the document. It allows labels (`for`), JavaScript (`getElementById`), and CSS to target the element. IDs must be **unique** across the entire document.

     **[⬆ Back to Top](#table-of-contents)**

110. ### What is the use of the name attribute in form controls?

     `name` **names the control for submission**. On submit, key–value pairs are built from each control's `name` and `value`. **Without a `name`, the control's value is not submitted.** It's also used for server-side processing and to group radio buttons.

     ```html
     <input type="text" name="city" value="London">  <!-- submits city=London -->
     ```

     **[⬆ Back to Top](#table-of-contents)**

111. ### What is the difference between id and name?

     | | `id` | `name` |
     | --- | --- | --- |
     | **Purpose** | Identify element in DOM | Identify data on submission |
     | **Uniqueness** | Must be unique | Can repeat (e.g., radio groups) |
     | **Used by** | `<label for>`, CSS, JS | Form submission, server |
     | **Submitted?** | No | Yes |

     A control often has **both** — `id` for labelling/styling and `name` for submission.

     **[⬆ Back to Top](#table-of-contents)**

112. ### What is the use of the placeholder attribute?

     `placeholder` displays **hint text** inside an empty `<input>` or `<textarea>`, showing the expected format. It **disappears** once the user starts typing. It must **not replace** a `<label>`.

     ```html
     <input type="tel" name="phone" placeholder="e.g., +1 800 555 1234">
     ```

     **[⬆ Back to Top](#table-of-contents)**

113. ### Why should placeholder not replace label?

     Placeholders **vanish on focus/input**, leaving no persistent description of the field. Screen readers may not announce them reliably, and low-contrast placeholder text is hard to read. Always provide a **visible `<label>`** and use placeholders only for supplementary hints.

     **[⬆ Back to Top](#table-of-contents)**

114. ### What is the use of the `<textarea>` tag?

     `<textarea>` lets users enter **multi-line text**. Attributes include `rows`, `cols`, `maxlength`, `minlength`, `wrap`, and `placeholder`. Unlike `<input>`, it's **not a void element** — the closing tag is required, and any text between the tags becomes the default value.

     ```html
     <label for="msg">Message</label>
     <textarea id="msg" name="message" rows="5" cols="40" maxlength="500"></textarea>
     ```

     **[⬆ Back to Top](#table-of-contents)**

115. ### What is the use of the `<select>` tag?

     `<select>` creates a **drop-down list**. Inside it, `<option>` elements define choices (with `value` for the submitted data). Add `multiple` for multi-select, and group options with `<optgroup>`.

     ```html
     <label for="country">Country</label>
     <select id="country" name="country">
       <optgroup label="Europe">
         <option value="uk">United Kingdom</option>
         <option value="fr">France</option>
       </optgroup>
       <optgroup label="Asia">
         <option value="in" selected>India</option>
       </optgroup>
     </select>
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Form Input Types

116. ### What is the use of input type="text"?

     Displays a **single-line text field** — the default type. It accepts any string and supports `maxlength`, `minlength`, `pattern`, and `size`.

     ```html
     <input type="text" name="fullname" maxlength="50" placeholder="Full name">
     ```

     **[⬆ Back to Top](#table-of-contents)**

117. ### What is the use of input type="email"?

     Validates that the value is a **well-formed email address** (basic pattern — presence of `@` and a domain). Browsers block submission on invalid input (unless `novalidate`) and may show an email-optimized keyboard on mobile. Add `multiple` to accept several comma-separated addresses.

     ```html
     <input type="email" name="email" required>
     ```

     **[⬆ Back to Top](#table-of-contents)**

118. ### What is the use of input type="password"?

     Displays **obscured characters** for password entry. The value is still transmitted in **plain text** unless the connection is HTTPS — the masking is purely visual. Use `autocomplete="new-password"` to let browsers suggest strong passwords or `autocomplete="current-password"` for login forms.

     ```html
     <input type="password" name="pwd" autocomplete="new-password" minlength="8" required>
     ```

     **[⬆ Back to Top](#table-of-contents)**

119. ### What is the use of input type="number"?

     Allows **numeric input**, showing spinner arrows in many browsers. Supports `min`, `max`, `step`, and `value`. The browser validates that the entry is a valid number within the step constraints.

     ```html
     <input type="number" name="quantity" min="1" max="10" step="1" value="1">
     ```

     **[⬆ Back to Top](#table-of-contents)**

120. ### What is the use of input type="date"?

     Provides a **date picker** UI. Values use ISO 8601 format (`YYYY-MM-DD`). Use `min`, `max`, and `step` to restrict selectable dates. Related types: `time`, `month`, `week`, `datetime-local`.

     ```html
     <input type="date" name="dob" min="1900-01-01" max="2025-12-31">
     ```

     **[⬆ Back to Top](#table-of-contents)**

121. ### What is the use of input type="time"?

     Allows **time selection** (hours/minutes, optionally seconds), using 24-hour `HH:MM` format. Use `step` to control intervals (e.g., `step="600"` for 10-minute increments).

     ```html
     <input type="time" name="appointment" min="09:00" max="17:00" step="900">
     ```

     **[⬆ Back to Top](#table-of-contents)**

122. ### What is the use of input type="datetime-local"?

     Allows selecting a **date and time without a timezone offset**, using `YYYY-MM-DDTHH:MM` format. Use `min`, `max`, and `step` to constrain values. Timezones must be handled separately if needed.

     ```html
     <input type="datetime-local" name="meeting" value="2025-06-01T14:30">
     ```

     **[⬆ Back to Top](#table-of-contents)**

123. ### What is the use of input type="checkbox"?

     Represents an **on/off toggle**. Each checkbox is independent. Use `checked` to preselect and `value` to define what is submitted when checked. Unchecked checkboxes submit nothing.

     ```html
     <input type="checkbox" id="news" name="subscribe" value="yes" checked>
     <label for="news">Subscribe to newsletter</label>
     ```

     **[⬆ Back to Top](#table-of-contents)**

124. ### What is the use of input type="radio"?

     Represents **one choice in a mutually exclusive set**. Radio buttons sharing the same `name` form a group; selecting one deselects the others. Use `checked` for a default.

     ```html
     <input type="radio" id="card" name="payment" value="card" checked>
     <label for="card">Credit Card</label>
     <input type="radio" id="paypal" name="payment" value="paypal">
     <label for="paypal">PayPal</label>
     ```

     **[⬆ Back to Top](#table-of-contents)**

125. ### What is the difference between checkbox and radio button?

     | | Checkbox | Radio button |
     | --- | --- | --- |
     | **Selection** | Multiple allowed | One per group |
     | **Grouping** | Independent | Shared `name` enforces exclusivity |
     | **Use case** | "Select all that apply" | "Choose one option" |

     **[⬆ Back to Top](#table-of-contents)**

126. ### What is the use of input type="file"?

     Provides a **file upload control** that opens a file picker. Use `multiple` for several files, `accept` to restrict types, and handle uploads server-side or via JavaScript (`FileReader`/`FormData`).

     ```html
     <input type="file" name="avatar" accept="image/png, image/jpeg" multiple>
     ```

     **[⬆ Back to Top](#table-of-contents)**

127. ### What is the use of input type="hidden"?

     Creates an **invisible input** carrying non-editable data (CSRF tokens, record IDs) submitted with the form. **Not for sensitive secrets** — values are visible in page source / dev tools.

     ```html
     <input type="hidden" name="csrf_token" value="a1b2c3d4">
     ```

     **[⬆ Back to Top](#table-of-contents)**

128. ### What is the use of input type="range"?

     Provides a **slider** for numeric values. Configure with `min`, `max`, `step`, and `value`. Often paired with JavaScript to display the current value, since the exact number isn't shown by default.

     ```html
     <input type="range" id="vol" name="volume" min="0" max="100" step="5" value="50">
     <output for="vol">50</output>
     ```

     **[⬆ Back to Top](#table-of-contents)**

129. ### What is the use of input type="color"?

     Displays a **color picker**; values are hex codes (`#RRGGBB`). Use `value` to set a default.

     ```html
     <input type="color" name="theme" value="#0077cc">
     ```

     **[⬆ Back to Top](#table-of-contents)**

130. ### What is the use of input type="search"?

     Creates a **search box** with enhanced UX features (e.g., a clear "×" button in some browsers). Behaviorally similar to `type="text"`, but it signals search intent to browsers and assistive technologies.

     ```html
     <input type="search" name="q" placeholder="Search products...">
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Form Validation

131. ### What is HTML5 form validation?

     HTML5 provides **built-in client-side validation**. Using input types (`email`, `url`, `number`) and attributes (`required`, `pattern`, `min`, `max`, `minlength`, `maxlength`, `step`), browsers validate input before submission and show error messages — unless `novalidate` is set. This reduces reliance on JavaScript for basic checks (though server-side validation is still mandatory).

     ```html
     <form>
       <input type="email" required>
       <input type="text" pattern="[0-9]{5}" title="5-digit ZIP code" required>
       <button>Submit</button>
     </form>
     ```

     The Constraint Validation API (`element.checkValidity()`, `setCustomValidity()`) lets JavaScript hook into this system.

     **[⬆ Back to Top](#table-of-contents)**

132. ### What is the use of the required attribute?

     `required` is a **Boolean attribute** indicating a field **must not be empty** on submission. Supported on text, email, password, select, checkbox, and more (not on hidden, range, color, or disabled inputs). Pair it with a **visible cue** (e.g., asterisk) and consider `aria-required="true"` for older assistive tech.

     ```html
     <input type="text" name="name" required aria-required="true">
     ```

     **[⬆ Back to Top](#table-of-contents)**

133. ### What is the use of the min attribute?

     `min` sets the **minimum acceptable value** for numeric and date/time inputs. Values below it fail validation. Must be ≤ `max` when both are set. Works with `number`, `range`, `date`, `datetime-local`, `month`, `week`, and `time`.

     ```html
     <input type="number" name="age" min="18">
     ```

     **[⬆ Back to Top](#table-of-contents)**

134. ### What is the use of the max attribute?

     `max` sets the **maximum acceptable value** for numeric and date/time inputs. Values above it fail validation. Must be ≥ `min` when both are present.

     ```html
     <input type="number" name="rating" min="1" max="5">
     ```

     **[⬆ Back to Top](#table-of-contents)**

135. ### What is the use of the minlength attribute?

     `minlength` specifies the **minimum number of characters** for text inputs and `<textarea>`. Shorter input triggers a validation error.

     ```html
     <input type="password" name="pwd" minlength="8" required>
     ```

     **[⬆ Back to Top](#table-of-contents)**

136. ### What is the use of the maxlength attribute?

     `maxlength` limits the **maximum number of characters** in an `<input>` or `<textarea>`. The browser prevents typing beyond the limit. Must be ≥ `minlength` if both are set.

     ```html
     <textarea name="bio" maxlength="200"></textarea>
     ```

     **[⬆ Back to Top](#table-of-contents)**

137. ### What is the use of the pattern attribute?

     `pattern` specifies a **regular expression** the value must match **entirely**. Works with `text`, `search`, `url`, `tel`, `email`, and `password`. Use `title` to describe the expected format (shown in the error tooltip).

     ```html
     <input type="text" pattern="[A-Za-z]{3}" title="Three letter country code">
     <input type="tel" pattern="[0-9]{3}-[0-9]{3}-[0-9]{4}" title="Format: 123-456-7890">
     ```

     **[⬆ Back to Top](#table-of-contents)**

138. ### What is the use of the step attribute?

     `step` defines valid **increments** for numeric and date/time inputs. For example, `step="5"` means values must differ from `min` by multiples of 5. The default is 1 for numbers; `any` allows any value.

     ```html
     <input type="number" name="price" min="0" step="0.01">  <!-- allows cents -->
     <input type="range" min="0" max="100" step="10">
     ```

     **[⬆ Back to Top](#table-of-contents)**

139. ### What is the use of the disabled attribute?

     `disabled` is a **Boolean attribute** making a control **non-interactive**. Disabled controls cannot receive focus, are skipped in the tab order, are styled greyed-out, and are **not submitted** with the form.

     ```html
     <input type="text" name="locked" value="N/A" disabled>
     ```

     **[⬆ Back to Top](#table-of-contents)**

140. ### What is the use of the readonly attribute?

     `readonly` makes an input **non-editable but still focusable**, and crucially **still submitted** with the form. Use it to display non-editable values that should reach the server.

     ```html
     <input type="text" name="userid" value="12345" readonly>
     ```

     **[⬆ Back to Top](#table-of-contents)**

141. ### What is the difference between disabled and readonly?

     | | `disabled` | `readonly` |
     | --- | --- | --- |
     | **Focusable?** | No | Yes |
     | **In tab order?** | No | Yes |
     | **Submitted?** | No | Yes |
     | **Editable?** | No | No |
     | **Use case** | Ignore field entirely | Show value, prevent edits, still submit |

     **[⬆ Back to Top](#table-of-contents)**

142. ### What is the use of novalidate?

     `novalidate` on a `<form>` **disables browser validation**, allowing submission even with constraint violations. Useful when you implement **custom validation** with JavaScript or rely solely on server-side validation.

     ```html
     <form novalidate>...</form>
     ```

     **[⬆ Back to Top](#table-of-contents)**

143. ### What is the use of autocomplete?

     `autocomplete` hints how the browser should **prefill** a control. Set it to `on`, `off`, or specific tokens like `given-name`, `email`, `cc-number`. Available on `<input>`, `<textarea>`, `<select>`, and `<form>`. Proper tokens improve UX and accessibility.

     ```html
     <input type="text" name="fname" autocomplete="given-name">
     <input type="email" name="email" autocomplete="email">
     <input type="password" autocomplete="current-password">
     ```

     **[⬆ Back to Top](#table-of-contents)**

144. ### What is the use of autofocus?

     `autofocus` (Boolean) **automatically focuses** a control when the page loads. Only **one** element per document should have it. Use thoughtfully — unexpected focus can disorient screen reader users and cause the page to scroll.

     ```html
     <input type="search" name="q" autofocus>
     ```

     **[⬆ Back to Top](#table-of-contents)**

145. ### How do you improve form accessibility?

     - Associate **`<label>`s** with all inputs.
     - Group related controls with **`<fieldset>` and `<legend>`**.
     - Provide error messages and instructions via **`aria-describedby`**.
     - Mark invalid fields with **`aria-invalid="true"`** and required fields with visible cues + `aria-required`.
     - Ensure a logical **focus/tab order**; avoid positive `tabindex`.
     - Don't rely on color alone to convey meaning.

     ```html
     <fieldset>
       <legend>Shipping Address</legend>
       <label for="street">Street</label>
       <input id="street" name="street" aria-describedby="street-help" required>
       <p id="street-help">Include apartment or unit number.</p>
     </fieldset>
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Semantic HTML

146. ### What is semantic HTML?

     **Semantic HTML** uses elements that describe their **meaning** in the context of their content, rather than generic containers (`<div>`, `<span>`). Examples: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<figure>`, `<time>`. Semantic markup improves accessibility (landmarks, roles), SEO (clearer structure), and maintainability.

     ```html
     <!-- Non-semantic -->
     <div class="header"><div class="nav">...</div></div>
     <!-- Semantic -->
     <header><nav>...</nav></header>
     ```

     **[⬆ Back to Top](#table-of-contents)**

147. ### Why is semantic HTML important?

     Semantic elements convey **meaning to browsers and assistive technologies**. Screen readers can navigate by landmarks; search engines better understand page structure; and the code is more readable and maintainable. Semantics are essential for accessible, device-agnostic design.

     **[⬆ Back to Top](#table-of-contents)**

148. ### What is the use of the `<header>` tag?

     `<header>` represents **introductory content** or navigational aids for its nearest sectioning ancestor or the document root. It often contains headings, logos, search forms, or navigation. A document can have multiple `<header>`s, but they must not be nested inside another `<header>` or `<footer>`.

     ```html
     <header>
       <h1>My Website</h1>
       <nav>...</nav>
     </header>
     ```

     **[⬆ Back to Top](#table-of-contents)**

149. ### What is the use of the `<footer>` tag?

     `<footer>` defines the **footer** for its nearest sectioning content or root — typically containing contact info, copyright, related links, or author details. Multiple footers are allowed (one per section). It must not be nested inside another `<header>` or `<footer>`.

     ```html
     <footer>
       <p>&copy; 2025 My Company. All rights reserved.</p>
     </footer>
     ```

     **[⬆ Back to Top](#table-of-contents)**

150. ### What is the use of the `<main>` tag?

     `<main>` represents the **dominant, unique content** of the `<body>`, excluding repeated elements like navigation, sidebars, headers, and footers. There must be **only one** `<main>` per document, and it should not be nested inside `<article>`, `<header>`, `<footer>`, `<aside>`, or `<nav>`.

     ```html
     <main id="main">
       <h1>Article Title</h1>
       <p>The primary content...</p>
     </main>
     ```

     **[⬆ Back to Top](#table-of-contents)**

151. ### What is the use of the `<section>` tag?

     `<section>` is a **generic thematic grouping** of related content, typically with its own heading. Use it when content forms a distinct part of the page (e.g., a "Features" or "Testimonials" block). If you only need a styling hook with no semantic meaning, use `<div>` instead.

     ```html
     <section>
       <h2>Our Services</h2>
       <p>...</p>
     </section>
     ```

     **[⬆ Back to Top](#table-of-contents)**

152. ### What is the use of the `<article>` tag?

     `<article>` represents a **self-contained composition** that could be independently distributed or reused — a blog post, news story, forum post, or product card. Articles can be nested (e.g., a comment within a post) and may include their own headers and footers.

     ```html
     <article>
       <h2>Breaking News</h2>
       <p>Story content...</p>
       <footer>By Jane Doe</footer>
     </article>
     ```

     **[⬆ Back to Top](#table-of-contents)**

153. ### What is the use of the `<aside>` tag?

     `<aside>` represents content **tangentially related** to the surrounding content — sidebars, pull quotes, call-outs, or related links. It can sit inside an `<article>` (side note) or outside it (complementary content like a sidebar).

     ```html
     <aside>
       <h3>Related Articles</h3>
       <ul><li><a href="#">Link 1</a></li></ul>
     </aside>
     ```

     **[⬆ Back to Top](#table-of-contents)**

154. ### What is the use of the `<address>` tag?

     `<address>` provides **contact information** for its nearest `<article>` or `<body>` ancestor — physical address, email, phone, or social links. Browsers usually render it in italics. It is **not** for arbitrary postal addresses (use `<p>` for those); it's specifically for contact details of the author/owner.

     ```html
     <address>
       Contact: <a href="mailto:hello@example.com">hello@example.com</a>
     </address>
     ```

     **[⬆ Back to Top](#table-of-contents)**

155. ### What is the difference between `<section>` and `<div>`?

     Both group content, but `<section>` is **semantic** (a thematic grouping with its own heading and meaning), while `<div>` is **generic** with no semantic meaning. Use `<section>` for conceptually related content; use `<div>` purely as a styling/scripting hook when no meaning is implied.

     **[⬆ Back to Top](#table-of-contents)**

156. ### What is the difference between `<article>` and `<section>`?

     `<article>` is for **self-contained, independently distributable** content (a blog post that makes sense on its own). `<section>` **groups related content within a page** that isn't necessarily standalone. An article may contain multiple sections; a section typically doesn't stand alone outside its context.

     **[⬆ Back to Top](#table-of-contents)**

157. ### What is the difference between `<main>` and `<body>`?

     `<body>` encompasses **all visible content** (including headers, navs, footers, sidebars). `<main>` is a **subsection of `<body>`** containing only the page's central, unique content — explicitly excluding repeated elements. There's one `<body>` and at most one `<main>` per document.

     **[⬆ Back to Top](#table-of-contents)**

158. ### Can a page have multiple `<main>` elements?

     **No.** A document should have **only one** `<main>` representing its primary content. (You may have multiple `<main>` elements in the DOM only if all but one have the `hidden` attribute — e.g., in single-page apps swapping views.) Multiple visible `<main>`s confuse assistive technologies.

     **[⬆ Back to Top](#table-of-contents)**

159. ### Can a page have multiple `<header>` elements?

     **Yes.** You can have a document-level `<header>` plus a `<header>` inside each `<section>` or `<article>`. Each introduces its own section. Just don't nest a `<header>` inside another `<header>` or a `<footer>`.

     **[⬆ Back to Top](#table-of-contents)**

160. ### Can a page have multiple `<footer>` elements?

     **Yes.** Footers can appear per section/article (for context-specific info like author or publication date) in addition to a document-level footer. The same nesting restriction applies — no footer inside a header or another footer.

     **[⬆ Back to Top](#table-of-contents)**


## Accessibility

161. ### What is web accessibility?

     **Web accessibility** means making websites usable by people with disabilities — visual, auditory, motor, and cognitive. Accessible sites are **Perceivable, Operable, Understandable, and Robust** (the POUR principles of WCAG). Accessibility benefits *all* users (e.g., captions help in noisy environments) and is a legal requirement in many jurisdictions.

     **[⬆ Back to Top](#table-of-contents)**

162. ### Why is accessibility important in HTML?

     HTML provides the **structural foundation** of a page. Proper semantic markup and ARIA ensure assistive technologies can interpret and operate the content. Accessibility **widens your audience**, improves SEO (semantic structure overlaps with crawler signals), reduces legal risk, and delivers a better experience for everyone.

     **[⬆ Back to Top](#table-of-contents)**

163. ### What is ARIA?

     **ARIA (Accessible Rich Internet Applications)** is a specification defining **roles, states, and properties** added to HTML to improve accessibility of dynamic content and custom widgets. ARIA **supplements** HTML when native semantics are insufficient — it does not change behavior or appearance, only the accessibility tree.

     ```html
     <div role="alert" aria-live="assertive">Form submitted successfully!</div>
     ```

     **[⬆ Back to Top](#table-of-contents)**

164. ### When should ARIA be used?

     Use ARIA **only when native HTML can't provide the needed semantics** — for example, custom widgets (tabs, accordions, comboboxes) needing roles like `tablist`/`tab`/`tabpanel` or states like `aria-expanded`. **Avoid redundant ARIA** on elements with built-in semantics (never put `role="button"` on a `<button>`).

     **[⬆ Back to Top](#table-of-contents)**

165. ### What is the first rule of ARIA?

     The **first rule of ARIA** is: *"Don't use ARIA unless you have to."* Prefer **native HTML elements**, which come with built-in semantics, keyboard support, and focus management. Add ARIA only when no native element achieves the required semantics. Misused ARIA can make a page *less* accessible than no ARIA at all.

     **[⬆ Back to Top](#table-of-contents)**

166. ### What are ARIA roles?

     **Roles** define **what an element is** (e.g., `role="button"`, `role="navigation"`, `role="dialog"`, `role="tablist"`). They tell assistive technologies how to present and interact with the element. Use them to make custom widgets behave like native counterparts — but always implement matching keyboard behavior too.

     **[⬆ Back to Top](#table-of-contents)**

167. ### What are ARIA attributes?

     **ARIA attributes** describe an element's **state or properties**. Examples: `aria-expanded`, `aria-pressed`, `aria-hidden`, `aria-checked`, `aria-describedby`, `aria-labelledby`, `aria-live`. They convey dynamic context to assistive technologies.

     ```html
     <button aria-expanded="false" aria-controls="menu">Menu</button>
     <ul id="menu" hidden>...</ul>
     ```

     **[⬆ Back to Top](#table-of-contents)**

168. ### What is aria-label?

     `aria-label` provides an **accessible name** for an element with no visible text label. Common for icon-only controls. Use it only when there's no visible text to reference.

     ```html
     <button aria-label="Close dialog">&times;</button>
     ```

     **[⬆ Back to Top](#table-of-contents)**

169. ### What is aria-labelledby?

     `aria-labelledby` references the **`id`(s) of other elements** whose text serves as the accessible name. The screen reader concatenates their text. Use it when a **visible label already exists** elsewhere.

     ```html
     <h2 id="dialog-title">Delete Account</h2>
     <div role="dialog" aria-labelledby="dialog-title">...</div>
     ```

     **[⬆ Back to Top](#table-of-contents)**

170. ### What is aria-describedby?

     `aria-describedby` references element `id`(s) providing **additional descriptive information** (help text, error messages) — it supplements, but does not replace, the label.

     ```html
     <input id="pwd" type="password" aria-describedby="pwd-hint">
     <p id="pwd-hint">Must be at least 8 characters.</p>
     ```

     **[⬆ Back to Top](#table-of-contents)**

171. ### What is the difference between aria-label and aria-labelledby?

     | | `aria-label` | `aria-labelledby` |
     | --- | --- | --- |
     | **Source of name** | Text in the attribute itself | Text from referenced element(s) |
     | **Visible label?** | No visible text | References visible text |
     | **Use when** | Icons / unlabeled controls | A visible label exists elsewhere |

     `aria-labelledby` takes precedence over `aria-label` if both are present.

     **[⬆ Back to Top](#table-of-contents)**

172. ### What is role="button"?

     Assigning `role="button"` to a non-button element (e.g., `<div>` or `<a>`) tells screen readers to treat it as a button. But you must **also** implement keyboard support (handle `Enter` and `Space`), focus management (`tabindex="0"`), and states (`aria-pressed`). **Prefer the native `<button>`**, which provides all of this for free.

     ```html
     <!-- Avoid; use <button> instead -->
     <div role="button" tabindex="0" onclick="save()" onkeydown="if(event.key==='Enter')save()">Save</div>
     ```

     **[⬆ Back to Top](#table-of-contents)**

173. ### Why should native HTML elements be preferred over ARIA?

     Native elements ship with **built-in semantics, keyboard behavior, and focus management**, so they're easier to implement correctly and require less code. ARIA adds complexity and must be manually maintained; **overusing or misusing it can break accessibility**. Native first, ARIA only to fill gaps.

     **[⬆ Back to Top](#table-of-contents)**

174. ### What is keyboard accessibility?

     **Keyboard accessibility** means all interactive elements can be **operated using only the keyboard** (Tab to move, Enter/Space to activate, arrow keys for widgets). Ensure focusable elements have **visible focus indicators** and a logical order. Many users — those with motor impairments or using screen readers — rely entirely on the keyboard.

     **[⬆ Back to Top](#table-of-contents)**

175. ### What is focus management?

     **Focus management** is controlling where keyboard focus goes when content appears or disappears. For example, when a **modal opens**, focus should move into it (and be trapped inside); when it closes, focus returns to the triggering element. Poor focus management leaves keyboard users lost or trapped.

     ```javascript
     // On modal open
     modal.querySelector('button, [href], input').focus();
     // On close, restore focus to trigger
     triggerButton.focus();
     ```

     **[⬆ Back to Top](#table-of-contents)**

176. ### What is the use of tabindex?

     `tabindex` controls keyboard focus order:

     | Value | Effect |
     | --- | --- |
     | `tabindex="0"` | Makes element focusable, in natural DOM order |
     | `tabindex="-1"` | Focusable only via JavaScript (`.focus()`), not Tab |
     | `tabindex="1+"` | Custom positive order — **avoid** (breaks natural flow) |

     ```html
     <div tabindex="0" role="button">Focusable custom control</div>
     ```

     **[⬆ Back to Top](#table-of-contents)**

177. ### What is the difference between tabindex="0" and tabindex="-1"?

     `tabindex="0"` inserts the element into the **natural tab sequence** (reachable via Tab, following DOM order). `tabindex="-1"` makes the element **programmatically focusable** (via `element.focus()`) but **removes it from Tab order** — useful for moving focus to a modal or an error message container.

     **[⬆ Back to Top](#table-of-contents)**

178. ### Why should positive tabindex values be avoided?

     Positive `tabindex` values (`1`, `2`, …) **override the natural DOM order**, creating a custom focus sequence that's hard to maintain and confusing when it diverges from the visual/reading order. They take precedence over all `tabindex="0"` elements, often producing erratic navigation. **Structure your HTML logically** so the natural order is correct instead.

     **[⬆ Back to Top](#table-of-contents)**

179. ### What is screen reader support?

     **Screen readers** (NVDA, JAWS, VoiceOver) convert content to speech or braille. Supporting them requires proper **semantic markup, headings, alt text, ARIA roles/states, and keyboard navigability**. Always **test** with real screen readers, as automated tools catch only a fraction of issues.

     **[⬆ Back to Top](#table-of-contents)**

180. ### How do you make images accessible?

     - Provide meaningful **`alt` text**; use `alt=""` for decorative images.
     - Add **captions/long descriptions** for complex images (charts, diagrams).
     - Don't convey information through **color or image alone** — provide text alternatives.
     - Use **`<figure>`/`<figcaption>`** to associate captions.
     - Ensure adequate **contrast** for images containing text.

     **[⬆ Back to Top](#table-of-contents)**

181. ### How do you make forms accessible?

     Associate **labels** with inputs; group related controls with **`<fieldset>`/`<legend>`**; provide instructions and errors via **`aria-describedby`**; mark required fields visibly and with `aria-required`; use `aria-invalid` for errors; and ensure full keyboard and screen reader support with a logical focus order.

     **[⬆ Back to Top](#table-of-contents)**

182. ### How do you make tables accessible?

     Use **`<caption>`** to describe the table, **`<th>` with `scope`** to associate headers with cells, and proper structure (`<thead>`/`<tbody>`/`<tfoot>`). **Avoid layout tables.** For complex tables, link cells to headers via `headers`/`id` or add a summary with `aria-describedby`.

     **[⬆ Back to Top](#table-of-contents)**

183. ### How do you make modals accessible?

     - On open, **move focus** into the modal; **trap focus** so Tab cycles within it.
     - Label it with **`aria-labelledby`** and describe with **`aria-describedby`**.
     - Set **`role="dialog"`** and **`aria-modal="true"`**.
     - **Hide the background** from assistive tech (`aria-hidden="true"` or `inert` on the rest of the page).
     - On close, **return focus** to the triggering element.
     - Support **Escape** to close.

     ```html
     <div role="dialog" aria-modal="true" aria-labelledby="title" aria-describedby="desc">
       <h2 id="title">Confirm Delete</h2>
       <p id="desc">This action cannot be undone.</p>
       <button>Cancel</button><button>Delete</button>
     </div>
     ```

     **[⬆ Back to Top](#table-of-contents)**

184. ### What is a landmark role?

     **Landmark roles** (e.g., `banner`, `navigation`, `main`, `complementary`, `contentinfo`, `search`) let screen reader users **jump between major page regions**. Many semantic elements provide **implicit landmarks**: `<header>` → banner, `<nav>` → navigation, `<main>` → main, `<aside>` → complementary, `<footer>` → contentinfo. Explicit `role` attributes are only needed on non-semantic elements.

     **[⬆ Back to Top](#table-of-contents)**

185. ### What are common HTML accessibility mistakes?

     - Using `<div>`/`<span>` instead of **semantic elements**.
     - **Missing `alt`** attributes on images.
     - Using **placeholders instead of labels**.
     - **Unassociated labels** and inputs.
     - Missing table **captions/headers**.
     - **No focus management** for dynamic content/modals.
     - **Positive `tabindex`** values.
     - Conveying meaning by **color alone**.
     - **Misusing ARIA** roles/attributes.

     **[⬆ Back to Top](#table-of-contents)**


## SEO (Search Engine Optimisation)

186. ### How does HTML affect SEO?

     Search engines **parse HTML** to understand page content. Proper semantic elements, logical headings, descriptive `alt` text, unique `<title>`s, and meta descriptions help crawlers index pages correctly. Clean markup, accessibility, fast rendering, and structured data all contribute to better rankings.

     **[⬆ Back to Top](#table-of-contents)**

187. ### What is the use of the `<title>` tag?

     `<title>` defines the **page title** shown in the browser tab and as the clickable headline in search results. It should **concisely summarise** the page and be unique per page. Screen readers announce it when the page loads.

     ```html
     <head><title>Affordable Running Shoes | Acme Sports</title></head>
     ```

     **[⬆ Back to Top](#table-of-contents)**

188. ### What is the use of the meta description tag?

     `<meta name="description">` provides a **summary** that search engines often display beneath the title in results. Aim for **50–160 characters**, unique per page, and compelling enough to earn clicks. It doesn't directly affect ranking but influences click-through rate.

     ```html
     <meta name="description" content="Shop durable, affordable running shoes with free shipping and 30-day returns.">
     ```

     **[⬆ Back to Top](#table-of-contents)**

189. ### What is the use of heading tags in SEO?

     Headings **structure content** and signal topic hierarchy to search engines. The `<h1>` should summarise the main topic; subsequent headings organise subtopics logically. A clean heading outline improves both readability and crawler comprehension.

     **[⬆ Back to Top](#table-of-contents)**

190. ### Why is semantic HTML useful for SEO?

     Semantic elements give search engines **context** about content meaning. `<article>` signals standalone content, `<nav>` marks navigation, `<header>`/`<footer>` denote intro/closing sections. This helps engines interpret, index, and rank pages more accurately than a sea of `<div>`s.

     **[⬆ Back to Top](#table-of-contents)**

191. ### What is canonical URL?

     A **canonical URL** is the **preferred version** of a page among duplicates (which arise from query params, tracking codes, or multiple paths). Specifying it tells search engines which URL to index, consolidating ranking signals and avoiding duplicate-content dilution.

     ```html
     <link rel="canonical" href="https://www.example.com/products/123" />
     ```

     **[⬆ Back to Top](#table-of-contents)**

192. ### How do you define a canonical URL in HTML?

     Place a `<link rel="canonical">` in the document `<head>` with the **full, absolute URL** of the canonical page. It should appear **once** per page.

     ```html
     <head>
       <link rel="canonical" href="https://www.example.com/products/123" />
     </head>
     ```

     **[⬆ Back to Top](#table-of-contents)**

193. ### What is the use of the robots meta tag?

     `<meta name="robots">` instructs crawlers how to **index and follow** a page. Common directives:

     | Directive | Effect |
     | --- | --- |
     | `index` / `noindex` | Allow / disallow indexing |
     | `follow` / `nofollow` | Follow / don't follow links |
     | `noarchive` | Don't store a cached copy |
     | `nosnippet` | Don't show a snippet |

     ```html
     <meta name="robots" content="noindex, nofollow">
     ```

     Only cooperative crawlers honor these directives.

     **[⬆ Back to Top](#table-of-contents)**

194. ### What is Open Graph metadata?

     **Open Graph (OG)** meta tags control how content appears when **shared on social platforms** (Facebook, LinkedIn) — producing rich previews with title, description, and image.

     ```html
     <meta property="og:title" content="Affordable Running Shoes">
     <meta property="og:description" content="Durable shoes with free shipping.">
     <meta property="og:image" content="https://example.com/shoe.jpg">
     <meta property="og:url" content="https://example.com/shoes">
     <meta property="og:type" content="website">
     ```

     **[⬆ Back to Top](#table-of-contents)**

195. ### What is Twitter Card metadata?

     **Twitter Cards** are like Open Graph but **specific to Twitter/X**, controlling shared-link appearance.

     ```html
     <meta name="twitter:card" content="summary_large_image">
     <meta name="twitter:title" content="Affordable Running Shoes">
     <meta name="twitter:description" content="Durable shoes with free shipping.">
     <meta name="twitter:image" content="https://example.com/shoe.jpg">
     <meta name="twitter:site" content="@acmesports">
     ```

     **[⬆ Back to Top](#table-of-contents)**

196. ### What is structured data?

     **Structured data** provides **machine-readable information** about content (usually via JSON-LD), enabling **rich results** like recipes, product ratings, FAQs, and event details. Vocabularies are defined by **Schema.org**.

     **[⬆ Back to Top](#table-of-contents)**

197. ### What is JSON-LD?

     **JSON-LD (JavaScript Object Notation for Linked Data)** encodes structured data as JSON inside a `<script type="application/ld+json">`. Search engines parse it to generate rich snippets. It's Google's recommended format because it keeps data separate from markup.

     ```html
     <script type="application/ld+json">
     {
       "@context": "https://schema.org",
       "@type": "Product",
       "name": "Running Shoe",
       "image": "https://example.com/shoe.jpg",
       "offers": { "@type": "Offer", "price": "79.00", "priceCurrency": "USD" }
     }
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

198. ### How do image alt attributes help SEO?

     Search engines can't "see" images, so they rely on **`alt` text** to understand content. Descriptive alt text improves ranking in **image search**, reinforces page relevance, and serves visually impaired users — a rare win-win for SEO and accessibility.

     **[⬆ Back to Top](#table-of-contents)**

199. ### What is the impact of duplicate title tags?

     Duplicate or missing `<title>` tags **confuse search engines** and can dilute ranking or reduce click-through rates. Each page should have a **unique, descriptive title**. Duplicates make it hard for engines to distinguish pages and may trigger quality penalties.

     **[⬆ Back to Top](#table-of-contents)**

200. ### What are common HTML SEO mistakes?

     - Missing or **duplicate titles/descriptions**.
     - **Non-semantic markup** (everything in `<div>`s).
     - Missing **`alt` attributes**.
     - **Illogical heading** structure.
     - Accidentally **blocking crawlers** (`noindex`, robots.txt).
     - No **canonical URLs** for duplicate content.
     - Heavy **render-blocking scripts** delaying content.

     **[⬆ Back to Top](#table-of-contents)**


## Performance

201. ### How can HTML affect page performance?

     HTML determines **resource loading order** and DOM size. Poor structure — render-blocking scripts in `<head>`, unoptimised images, bloated DOM — slows rendering. Good practices: **defer non-critical scripts, lazy-load images/iframes, minify markup, and keep the DOM small**.

     **[⬆ Back to Top](#table-of-contents)**

202. ### What is the critical rendering path?

     The **critical rendering path** is the sequence the browser follows to turn HTML/CSS/JS into pixels: parse HTML → build **DOM**, parse CSS → build **CSSOM**, combine into the **render tree**, then **layout** and **paint**. Render-blocking resources (CSS, synchronous JS) delay this path. Optimising it improves perceived load speed.

     **[⬆ Back to Top](#table-of-contents)**

203. ### What is a render-blocking resource?

     A **render-blocking resource** (CSS or synchronous JavaScript) **halts rendering** until it's downloaded, parsed, and executed. CSS in `<head>` is necessary to avoid a flash of unstyled content, but heavy synchronous `<script>`s should be **deferred or loaded asynchronously**.

     **[⬆ Back to Top](#table-of-contents)**

204. ### How do you load CSS efficiently in HTML?

     - Put **critical CSS** in `<head>` via `<link rel="stylesheet">` (or inline it).
     - **Split** CSS and load non-critical styles asynchronously (e.g., `media="print"` swapped to `all` on load, or `rel="preload"`).
     - Avoid huge inline `<style>` blocks that prevent caching.

     ```html
     <link rel="stylesheet" href="critical.css">
     <link rel="preload" href="non-critical.css" as="style" onload="this.rel='stylesheet'">
     ```

     **[⬆ Back to Top](#table-of-contents)**

205. ### How do you load JavaScript efficiently in HTML?

     Place scripts at the **end of `<body>`** or use **`async`** or **`defer`** on `<script>`. `async` executes as soon as downloaded (order not guaranteed); `defer` executes after parsing, preserving order. Use `defer` for DOM-dependent or ordered scripts and `async` for independent ones (e.g., analytics).

     ```html
     <script src="app.js" defer></script>
     <script src="analytics.js" async></script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

206. ### What is the difference between async and defer?

     | | `async` | `defer` |
     | --- | --- | --- |
     | **Download** | Parallel with parsing | Parallel with parsing |
     | **Execution** | As soon as ready (interrupts parsing) | After HTML fully parsed |
     | **Order preserved?** | No | Yes |
     | **Best for** | Independent scripts (ads, analytics) | DOM-dependent / ordered scripts |

     Both download without blocking parsing; the difference is **when and in what order** they execute.

     **[⬆ Back to Top](#table-of-contents)**

207. ### When should defer be used?

     Use `defer` for scripts that **need the parsed DOM** or **must run in order** (e.g., your app code, libraries with dependencies). Deferred scripts execute sequentially after parsing, just before `DOMContentLoaded`.

     **[⬆ Back to Top](#table-of-contents)**

208. ### When should async be used?

     Use `async` for **self-contained scripts** that don't depend on the DOM or other scripts — analytics, ads, third-party widgets. Since execution order isn't guaranteed, never use `async` for interdependent scripts.

     **[⬆ Back to Top](#table-of-contents)**

209. ### What is preload in HTML?

     `<link rel="preload">` tells the browser to **fetch a resource early** (high priority) — critical fonts, scripts, styles, or hero images — before it's discovered naturally. You must specify the `as` attribute to set the correct priority and request headers.

     ```html
     <link rel="preload" href="hero.webp" as="image">
     <link rel="preload" href="main.js" as="script">
     <link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>
     ```

     **[⬆ Back to Top](#table-of-contents)**

210. ### What is prefetch in HTML?

     `<link rel="prefetch">` hints the browser to **fetch resources likely needed for future navigation** (e.g., the next page) during idle time, storing them in cache at **low priority**. It speeds up subsequent navigations.

     ```html
     <link rel="prefetch" href="/next-page.html">
     ```

     **[⬆ Back to Top](#table-of-contents)**

211. ### What is preconnect in HTML?

     `<link rel="preconnect">` instructs the browser to **establish an early connection** (DNS lookup + TCP handshake + TLS negotiation) to an external origin before resources are requested, **reducing latency**. Use it for critical third-party origins; don't overuse it (connections are limited resources).

     ```html
     <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
     ```

     **[⬆ Back to Top](#table-of-contents)**

212. ### What is dns-prefetch in HTML?

     `<link rel="dns-prefetch">` tells the browser to **resolve a domain's DNS early**. It's a lighter-weight subset of `preconnect` (DNS only, no TCP/TLS), useful for domains whose resources may be needed soon but aren't critical. Often paired with `preconnect` as a fallback.

     ```html
     <link rel="dns-prefetch" href="//cdn.example.com">
     ```

     **[⬆ Back to Top](#table-of-contents)**

213. ### What is lazy loading?

     **Lazy loading** defers loading **off-screen resources** (images, iframes) until they're near the viewport, reducing initial load and bandwidth. Use `loading="lazy"` and always set `width`/`height` to prevent layout shifts.

     ```html
     <img src="below-fold.jpg" alt="..." loading="lazy" width="600" height="400">
     <iframe src="map.html" loading="lazy"></iframe>
     ```

     **[⬆ Back to Top](#table-of-contents)**

214. ### How do responsive images improve performance?

     Using `srcset` and `sizes`, the browser downloads only the **appropriately sized image** for the device, avoiding wasteful large downloads on small screens. This reduces bytes transferred and speeds up loading — especially impactful on mobile.

     **[⬆ Back to Top](#table-of-contents)**

215. ### How do you reduce layout shift using HTML?

     Cumulative Layout Shift (CLS) hurts UX and Core Web Vitals. To reduce it:

     - Always set **`width`/`height`** (or `aspect-ratio`) on images, video, and iframes.
     - **Reserve space** for ads, embeds, and dynamic content.
     - Avoid **inserting content above existing content** after load.
     - Even lazy-loaded media should declare dimensions.

     ```html
     <img src="photo.jpg" alt="..." width="800" height="600" loading="lazy">
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Meta Tags and Head

216. ### What is the use of the `<meta>` tag?

     `<meta>` provides **document metadata** in the `<head>` — character set, viewport, description, author, HTTP-equiv headers, and more. It's not rendered but is consumed by browsers, search engines, and social platforms.

     ```html
     <meta charset="UTF-8">
     <meta name="viewport" content="width=device-width, initial-scale=1">
     <meta name="author" content="Jane Doe">
     ```

     **[⬆ Back to Top](#table-of-contents)**

217. ### What is the viewport meta tag?

     The **viewport meta tag** controls the viewport's size and scale on mobile devices. `width=device-width` matches the device width; `initial-scale=1` sets the initial zoom. Avoid `user-scalable=no` / `maximum-scale=1`, which disable zoom and harm accessibility.

     ```html
     <meta name="viewport" content="width=device-width, initial-scale=1">
     ```

     **[⬆ Back to Top](#table-of-contents)**

218. ### Why is the viewport meta tag important for responsive design?

     Without it, mobile browsers assume a **desktop-width viewport (~980px)** and shrink the page, making text tiny and forcing zoom. The viewport tag tells browsers to **adapt layout to the device width**, enabling responsive designs and proper media-query behavior.

     **[⬆ Back to Top](#table-of-contents)**

219. ### What is character encoding?

     **Character encoding** defines how characters map to bytes. **UTF-8** is the web standard because it represents virtually every character from all writing systems. Declaring `<meta charset="UTF-8">` ensures correct text interpretation and prevents garbled characters (mojibake).

     **[⬆ Back to Top](#table-of-contents)**

220. ### What is the use of `<meta charset="UTF-8">`?

     It declares that the document uses **UTF-8 encoding**, which supports nearly all characters and is recommended by HTML5/W3C. Place it **early in `<head>`** (within the first 1024 bytes) so the browser parses subsequent text correctly.

     ```html
     <head>
       <meta charset="UTF-8">
       <title>...</title>
     </head>
     ```

     **[⬆ Back to Top](#table-of-contents)**

221. ### What is the use of the `<link>` tag?

     `<link>` connects the document to **external resources**. Common uses: stylesheets (`rel="stylesheet"`), icons (`rel="icon"`), preloading/preconnecting (`rel="preload"`, `rel="preconnect"`), and canonical URLs (`rel="canonical"`). `rel` defines the relationship; `href` provides the URL.

     ```html
     <link rel="stylesheet" href="styles.css">
     <link rel="icon" href="/favicon.ico">
     <link rel="canonical" href="https://example.com/page">
     ```

     **[⬆ Back to Top](#table-of-contents)**

222. ### What is the use of the `<base>` tag?

     `<base>` sets the **base URL** for all relative URLs in the document. It must be in `<head>`, and only **one** is allowed. Use with caution — it affects every relative link, anchor, and resource.

     ```html
     <base href="https://cdn.example.com/">
     <img src="images/logo.png"><!-- resolves to https://cdn.example.com/images/logo.png -->
     ```

     **[⬆ Back to Top](#table-of-contents)**

223. ### What is favicon?

     A **favicon** is a small icon representing the site, shown in the browser tab, bookmarks, and address bar. It's typically a `.ico`, `.png`, or `.svg` file linked in `<head>`.

     ```html
     <link rel="icon" href="/favicon.ico" type="image/x-icon">
     ```

     **[⬆ Back to Top](#table-of-contents)**

224. ### How do you add favicon in HTML?

     Place the icon file on your site and link it in `<head>`. For multiple platforms, include several variants (Apple touch icon, mask icon) with sizes.

     ```html
     <link rel="icon" type="image/png" sizes="32x32" href="/favicon-32.png">
     <link rel="icon" type="image/svg+xml" href="/favicon.svg">
     <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
     ```

     **[⬆ Back to Top](#table-of-contents)**

225. ### What is the use of theme-color meta tag?

     `<meta name="theme-color">` sets the **browser UI theme color** on supported devices (e.g., the mobile address bar or PWA title bar), enhancing branding. It can respond to light/dark mode via `media`.

     ```html
     <meta name="theme-color" content="#0077cc">
     <meta name="theme-color" content="#0d1117" media="(prefers-color-scheme: dark)">
     ```

     **[⬆ Back to Top](#table-of-contents)**


## HTML APIs and Advanced Concepts

226. ### What is the Web Storage API?

     The **Web Storage API** offers client-side key–value storage via `localStorage` and `sessionStorage`. It stores **strings** through the `Storage` interface. `localStorage` persists across sessions; `sessionStorage` lasts only for the tab session. It's **synchronous**, so avoid storing large data (keep it to a few MB) to prevent blocking the main thread.

     ```javascript
     localStorage.setItem('theme', 'dark');
     const theme = localStorage.getItem('theme'); // "dark"
     localStorage.removeItem('theme');
     sessionStorage.setItem('cartId', 'abc123'); // cleared when tab closes
     ```

     **[⬆ Back to Top](#table-of-contents)**

227. ### What is the difference between localStorage and sessionStorage?

     | | `localStorage` | `sessionStorage` |
     | --- | --- | --- |
     | **Lifetime** | No expiration; persists across sessions | Cleared when tab/browser closes |
     | **Scope** | Shared across tabs of same origin | Per-tab |
     | **Capacity** | ~5–10 MB | ~5 MB |
     | **API** | `setItem`/`getItem`/`removeItem`/`clear` | Same |

     Both store **strings only** — serialize objects with `JSON.stringify()` and parse with `JSON.parse()`.

     **[⬆ Back to Top](#table-of-contents)**

228. ### What is IndexedDB?

     **IndexedDB** is a low-level, **asynchronous** API for storing large amounts of **structured data** (objects, files, blobs) client-side, with indexes and transactions for high-performance queries. Unlike Web Storage's simple string key–values, IndexedDB suits offline-capable apps and complex data.

     ```javascript
     const request = indexedDB.open('myDB', 1);
     request.onupgradeneeded = (e) => {
       e.target.result.createObjectStore('users', { keyPath: 'id' });
     };
     ```

     **[⬆ Back to Top](#table-of-contents)**

229. ### What is the History API?

     The **History API** lets you interact with the browser's session history. `history.back()`, `history.forward()`, and `history.go()` navigate the stack. `pushState()` and `replaceState()` **change the URL without a full page reload**, powering single-page application (SPA) routing.

     ```javascript
     history.pushState({ page: 2 }, "Page 2", "/page2");
     window.addEventListener('popstate', (e) => console.log(e.state));
     ```

     **[⬆ Back to Top](#table-of-contents)**

230. ### What is the Geolocation API?

     The **Geolocation API** lets web apps obtain the user's geographic location (with permission). `getCurrentPosition()` retrieves the current position; `watchPosition()` monitors changes. It requires a **secure context (HTTPS)** and explicit **user consent**.

     ```javascript
     navigator.geolocation.getCurrentPosition(
       (pos) => console.log(pos.coords.latitude, pos.coords.longitude),
       (err) => console.error(err.message)
     );
     ```

     **[⬆ Back to Top](#table-of-contents)**

231. ### What is the Drag and Drop API?

     The **Drag and Drop API** enables dragging elements and dropping them on targets. It defines events — `dragstart`, `dragover`, `drop`, `dragend` — and a `dataTransfer` object for carrying data. Mark elements draggable with the `draggable="true"` attribute. Use cases: reordering within a page, dragging data out, and dragging data in.

     ```html
     <div draggable="true" id="item">Drag me</div>
     <div id="dropzone">Drop here</div>
     <script>
       const item = document.getElementById('item');
       const zone = document.getElementById('dropzone');
       item.addEventListener('dragstart', (e) => e.dataTransfer.setData('text/plain', 'item'));
       zone.addEventListener('dragover', (e) => e.preventDefault()); // allow drop
       zone.addEventListener('drop', (e) => {
         e.preventDefault();
         zone.appendChild(item);
       });
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

232. ### What is the Clipboard API?

     The **Clipboard API** provides asynchronous read/write access to the system clipboard, available only in **secure contexts (HTTPS)**. Methods like `navigator.clipboard.writeText()` and `readText()` implement custom copy/paste.

     ```javascript
     // Copy
     await navigator.clipboard.writeText('Copied text!');
     // Paste
     const text = await navigator.clipboard.readText();
     ```

     **[⬆ Back to Top](#table-of-contents)**

233. ### What is the Fullscreen API?

     The **Fullscreen API** presents an element in fullscreen mode. `element.requestFullscreen()` enters fullscreen (must be triggered by user interaction); `document.exitFullscreen()` exits. The element then matches the `:fullscreen` CSS pseudo-class.

     ```html
     <video id="my-video" controls><source src="movie.mp4" type="video/mp4"></video>
     <button onclick="document.getElementById('my-video').requestFullscreen()">Fullscreen</button>
     ```

     **[⬆ Back to Top](#table-of-contents)**

234. ### What is the Canvas API?

     The **Canvas API** provides a **2D drawing context** for the `<canvas>` element. Get the context with `canvas.getContext('2d')`, then call methods like `fillRect()`, `arc()`, and `drawImage()`. Canvas is **pixel-based (raster)**, ideal for games, data visualisation, and dynamic graphics.

     ```html
     <canvas id="c" width="200" height="100"></canvas>
     <script>
       const ctx = document.getElementById('c').getContext('2d');
       ctx.fillStyle = 'teal';
       ctx.fillRect(10, 10, 150, 80);
       ctx.beginPath();
       ctx.arc(100, 50, 30, 0, Math.PI * 2);
       ctx.fill();
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

235. ### What is the difference between Canvas and SVG?

     | | Canvas | SVG |
     | --- | --- | --- |
     | **Type** | Raster (pixel-based) | Vector (DOM-based) |
     | **Scalability** | Loses quality when scaled | Scales losslessly |
     | **DOM** | Single element; shapes not in DOM | Each shape is a DOM node |
     | **Interactivity** | Manual hit-testing in JS | Native events per element |
     | **Accessibility** | Hard (needs fallback) | Better (elements addressable) |
     | **Best for** | Frequent redraws, games, many objects | Static/interactive scalable graphics, icons |

     **[⬆ Back to Top](#table-of-contents)**

236. ### What is the use of the `<canvas>` tag?

     `<canvas>` provides a **drawable pixel region** controlled via JavaScript. Without scripting it shows nothing (you can place fallback content inside). Set dimensions via the `width`/`height` attributes (not just CSS, which scales/blurs the bitmap). Used for animations, games, charts, and image manipulation.

     ```html
     <canvas id="game" width="800" height="600">
       Your browser does not support canvas.
     </canvas>
     ```

     **[⬆ Back to Top](#table-of-contents)**

237. ### What is the use of the `<template>` tag?

     `<template>` holds **inert HTML** that is **not rendered** when the page loads. Its content can be **cloned and inserted** via JavaScript (`template.content.cloneNode(true)`), making it ideal for reusable markup (list rows, cards) without repeated server output.

     ```html
     <template id="card-tpl">
       <div class="card"><h3></h3><p></p></div>
     </template>
     <script>
       const tpl = document.getElementById('card-tpl');
       const clone = tpl.content.cloneNode(true);
       clone.querySelector('h3').textContent = 'Title';
       document.body.appendChild(clone);
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

238. ### What is the use of the `<slot>` tag?

     `<slot>` is used inside Web Component templates to create **placeholders** filled with markup when the component is used. Slots can be **named** (`name="..."`); unnamed slots provide default content projection. This enables flexible, composable custom elements.

     ```html
     <!-- Inside a component's shadow DOM template -->
     <slot name="title">Default Title</slot>
     <slot>Default body content</slot>

     <!-- Usage -->
     <my-card>
       <span slot="title">Custom Title</span>
       <p>Projected body content.</p>
     </my-card>
     ```

     **[⬆ Back to Top](#table-of-contents)**

239. ### What are Web Components?

     **Web Components** are a set of technologies for building **reusable, encapsulated custom elements** without frameworks:

     - **Custom Elements** — define new tags with their own behavior.
     - **Shadow DOM** — encapsulate internal markup and styles.
     - **HTML Templates** (`<template>`, `<slot>`) — reusable structure and content projection.

     ```javascript
     class MyGreeting extends HTMLElement {
       connectedCallback() {
         const shadow = this.attachShadow({ mode: 'open' });
         shadow.innerHTML = `<p>Hello, ${this.getAttribute('name')}!</p>`;
       }
     }
     customElements.define('my-greeting', MyGreeting);
     // Usage: <my-greeting name="World"></my-greeting>
     ```

     **[⬆ Back to Top](#table-of-contents)**

240. ### What is Shadow DOM?

     **Shadow DOM** provides **encapsulation** for an element's DOM and CSS. Attaching a shadow root (`element.attachShadow({ mode: 'open' })`) isolates its subtree from the main document — page styles don't leak in, and component styles don't leak out, preventing naming collisions and style bleed.

     ```javascript
     const host = document.querySelector('#widget');
     const shadow = host.attachShadow({ mode: 'open' });
     shadow.innerHTML = `<style>p { color: red; }</style><p>Scoped styling</p>`;
     ```

     **[⬆ Back to Top](#table-of-contents)**

241. ### What is the Web Workers API?

     **Web Workers** run JavaScript on a **background thread**, separate from the main UI thread, preventing heavy computation from freezing the page. Workers communicate with the main thread via `postMessage()` and can't directly access the DOM. Ideal for data crunching, parsing, or image processing.

     ```javascript
     // main.js
     const worker = new Worker('worker.js');
     worker.postMessage({ numbers: [1, 2, 3] });
     worker.onmessage = (e) => console.log('Sum:', e.data);

     // worker.js
     onmessage = (e) => {
       const sum = e.data.numbers.reduce((a, b) => a + b, 0);
       postMessage(sum);
     };
     ```

     **[⬆ Back to Top](#table-of-contents)**

242. ### What is the Fetch API?

     The **Fetch API** provides a modern, **promise-based** interface for making HTTP requests, replacing the older `XMLHttpRequest`. It's commonly used to submit forms or load data asynchronously without a page reload.

     ```javascript
     async function loadUser(id) {
       try {
         const res = await fetch(`/api/users/${id}`);
         if (!res.ok) throw new Error(`HTTP ${res.status}`);
         const user = await res.json();
         return user;
       } catch (err) {
         console.error('Fetch failed:', err);
       }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

243. ### What is the Intersection Observer API?

     The **Intersection Observer API** asynchronously detects when an element enters or leaves the viewport (or another element), without expensive scroll listeners. It powers **lazy loading, infinite scroll, and scroll-triggered animations** efficiently.

     ```javascript
     const observer = new IntersectionObserver((entries) => {
       entries.forEach((entry) => {
         if (entry.isIntersecting) {
           entry.target.classList.add('visible');
           observer.unobserve(entry.target);
         }
       });
     }, { threshold: 0.1 });

     document.querySelectorAll('.fade-in').forEach((el) => observer.observe(el));
     ```

     **[⬆ Back to Top](#table-of-contents)**

244. ### What is the contenteditable attribute?

     `contenteditable` is a **global attribute** that makes any element's content **editable directly in the browser**, turning it into a rich-text editing surface. Values: `true`, `false`, or `plaintext-only`. It underpins WYSIWYG editors.

     ```html
     <div contenteditable="true">Click to edit this text directly.</div>
     <script>
       const editor = document.querySelector('[contenteditable]');
       editor.addEventListener('input', () => console.log(editor.innerHTML));
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

245. ### What is the `<dialog>` element?

     `<dialog>` is a **native modal/non-modal dialog** element. `showModal()` opens it as a modal (with a backdrop and focus trapping); `show()` opens it non-modally; `close()` closes it. It handles much of the accessibility (focus, Escape to close) that custom modals require manually.

     ```html
     <dialog id="confirm">
       <p>Are you sure?</p>
       <button onclick="document.getElementById('confirm').close()">Cancel</button>
     </dialog>
     <button onclick="document.getElementById('confirm').showModal()">Open</button>
     ```

     **[⬆ Back to Top](#table-of-contents)**

246. ### What is the `<details>` and `<summary>` element?

     `<details>` creates a **native disclosure widget** (expand/collapse) with no JavaScript. `<summary>` provides the visible, clickable heading; the rest of the content is hidden until expanded. Add the `open` attribute to expand by default. (The Table of Contents in this very document uses `<details>`/`<summary>`.)

     ```html
     <details open>
       <summary>Click to toggle</summary>
       <p>Hidden content revealed when expanded.</p>
     </details>
     ```

     **[⬆ Back to Top](#table-of-contents)**

247. ### What are data-* attributes?

     **`data-*` attributes** store **custom data** on any element without affecting rendering. Access them via JavaScript through the `dataset` property (camelCased) or CSS via `attr()`. Useful for attaching state, configuration, or identifiers to elements.

     ```html
     <button data-product-id="42" data-price="19.99">Add to Cart</button>
     <script>
       const btn = document.querySelector('button');
       console.log(btn.dataset.productId); // "42"
       console.log(btn.dataset.price);     // "19.99"
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

248. ### What is the difference between defer scripts and DOMContentLoaded?

     A **`defer` script** downloads in parallel and executes **after HTML parsing but before** the `DOMContentLoaded` event fires (and deferred scripts run in document order). The **`DOMContentLoaded` event** fires once the DOM is fully parsed and all deferred scripts have executed — it's where non-deferred inline code typically waits for the DOM.

     ```html
     <script src="app.js" defer></script>  <!-- runs after parse, before DOMContentLoaded -->
     <script>
       document.addEventListener('DOMContentLoaded', () => {
         console.log('DOM ready; deferred scripts already ran');
       });
     </script>
     ```

     **[⬆ Back to Top](#table-of-contents)**

249. ### What are common HTML security best practices?

     - Use a **Content Security Policy (CSP)** to restrict script/resource sources, mitigating XSS.
     - **Avoid inline JavaScript**; prefer external scripts allowed by CSP.
     - Use the **`sandbox`** attribute on `<iframe>` to limit embedded content's capabilities.
     - **Validate and sanitise** user input server-side; escape output to prevent XSS.
     - Add **`rel="noopener noreferrer"`** to `target="_blank"` links.
     - Use **HTTPS** everywhere; include **CSRF tokens** on forms.
     - Don't expose sensitive data in the DOM or hidden fields.

     ```html
     <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self'">
     ```

     **[⬆ Back to Top](#table-of-contents)**

250. ### What is the use of the sandbox attribute in iframe?

     The `sandbox` attribute **restricts** content embedded via `<iframe>`. With **no value**, it disables scripts, forms, plugins, and top-level navigation. You **selectively re-enable** capabilities with tokens like `allow-scripts`, `allow-forms`, `allow-same-origin`, `allow-popups`, and `allow-modals`. This mitigates risks like clickjacking and malicious scripts.

     ```html
     <iframe src="https://example.com" sandbox="allow-scripts allow-same-origin"></iframe>
     ```

     > Note: combining `allow-scripts` and `allow-same-origin` lets framed content remove its own sandboxing if it's from your origin — grant tokens cautiously.

     **[⬆ Back to Top](#table-of-contents)**

---

### Disclaimer

The questions and answers in this repository are a curated summary of commonly asked HTML interview questions. They cover concepts from foundational through advanced depth, including semantic HTML, accessibility, SEO, performance, and modern browser APIs. There is no guarantee that these exact questions will appear in any given interview — the purpose is to help you rapidly review key concepts and build deep understanding. Code examples use JavaScript where scripting is required, since HTML's primary scripting companion in the browser is JS. Contributions and corrections are welcome.

Good luck with your interview 😊

---
