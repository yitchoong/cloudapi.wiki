<!DOCTYPE html>
<html>
  <head>
    <title>prospects</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    

    <style>
    .markdown-preview-enhanced pre.editor-colors.editor-colors,
.markdown-preview-enhanced code {
  background-color: #f7f7f7 !important;
}
pre.editor-colors {
  background-color: #fff;
  color: #333;
}
pre.editor-colors .line.cursor-line {
  background-color: #f5f5f5;
}
pre.editor-colors .invisible {
  color: #c0c0c0;
}
pre.editor-colors .cursor {
  border-left: 2px solid #000;
}
pre.editor-colors .selection .region {
  background-color: #c8c8fa;
}
pre.editor-colors .bracket-matcher .region {
  border-bottom: 1px solid #000;
  box-sizing: border-box;
}
pre.editor-colors .invisible-character {
  color: #c0c0c0;
}
pre.editor-colors .indent-guide {
  color: #c0c0c0;
}
pre.editor-colors .wrap-guide {
  background-color: #c0c0c0;
}
pre.editor-colors .gutter {
  background-color: #fff;
  color: #333;
}
pre.editor-colors .gutter .line-number {
  color: #333;
  -webkit-font-smoothing: antialiased;
}
pre.editor-colors .gutter .line-number.cursor-line {
  color: #333;
  background-color: #f5f5f5;
}
pre.editor-colors .gutter .line-number.cursor-line-no-selection {
  background-color: transparent;
}
pre.editor-colors .gutter .line-number .icon-right {
  color: #333;
}
pre.editor-colors .gutter:not(.git-diff-icon) .line-number.git-line-removed.git-line-removed::before {
  bottom: -3px;
}
pre.editor-colors .gutter:not(.git-diff-icon) .line-number.git-line-removed::after {
  content: "";
  position: absolute;
  left: 0px;
  bottom: 0px;
  width: 25px;
  border-bottom: 1px dotted rgba(255, 236, 236, 0.5);
  pointer-events: none;
}
pre.editor-colors .gutter .line-number.folded,
pre.editor-colors .gutter .line-number:after,
pre.editor-colors .fold-marker:after {
  color: #333;
}
pre.editor-colors .search-results .mpe-syntax--marker .region {
  background-color: transparent;
  border: 1px solid #ed6a43;
}
pre.editor-colors .search-results .mpe-syntax--marker.current-result .region {
  border: 1px solid #fff;
}
.mpe-syntax--comment,
.mpe-syntax--punctuation.mpe-syntax--definition.mpe-syntax--comment,
.mpe-syntax--string.mpe-syntax--comment {
  color: #969896;
}
.mpe-syntax--constant,
.mpe-syntax--entity.mpe-syntax--name.mpe-syntax--constant,
.mpe-syntax--variable.mpe-syntax--other.mpe-syntax--constant,
.mpe-syntax--variable.mpe-syntax--language {
  color: #0086b3;
}
.mpe-syntax--entity,
.mpe-syntax--entity.mpe-syntax--name {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #795da3;
}
.mpe-syntax--variable.mpe-syntax--parameter.mpe-syntax--function {
  color: #333;
}
.mpe-syntax--entity.mpe-syntax--name.mpe-syntax--tag {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #63a35c;
}
.mpe-syntax--keyword {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #a71d5d;
}
.mpe-syntax--storage,
.mpe-syntax--storage.mpe-syntax--type {
  color: #a71d5d;
}
.mpe-syntax--storage.mpe-syntax--modifier.mpe-syntax--package,
.mpe-syntax--storage.mpe-syntax--modifier.mpe-syntax--import,
.mpe-syntax--storage.mpe-syntax--type.mpe-syntax--java {
  color: #333;
}
.mpe-syntax--string,
.mpe-syntax--punctuation.mpe-syntax--definition.mpe-syntax--string,
.mpe-syntax--string .mpe-syntax--punctuation.mpe-syntax--section.mpe-syntax--embedded .mpe-syntax--source {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #183691;
}
.mpe-syntax--support {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #0086b3;
}
.mpe-syntax--meta.mpe-syntax--property-name {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #0086b3;
}
.mpe-syntax--variable {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #ed6a43;
}
.mpe-syntax--variable.mpe-syntax--other {
  color: #333;
}
.mpe-syntax--invalid.mpe-syntax--broken {
  font-weight: bold;
  font-style: italic;
  text-decoration: underline;
  color: #b52a1d;
}
.mpe-syntax--invalid.mpe-syntax--deprecated {
  font-weight: bold;
  font-style: italic;
  text-decoration: underline;
  color: #b52a1d;
}
.mpe-syntax--invalid.mpe-syntax--illegal {
  font-style: italic;
  text-decoration: underline;
  background-color: #b52a1d;
  color: #f8f8f8;
}
.mpe-syntax--carriage-return {
  font-style: italic;
  text-decoration: underline;
  background-color: #b52a1d;
  color: #f8f8f8;
  undefined: ^M;
}
.mpe-syntax--invalid.mpe-syntax--unimplemented {
  font-weight: bold;
  font-style: italic;
  text-decoration: underline;
  color: #b52a1d;
}
.mpe-syntax--message.mpe-syntax--error {
  color: #b52a1d;
}
.mpe-syntax--string .mpe-syntax--source {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #333;
}
.mpe-syntax--string .mpe-syntax--variable {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #0086b3;
}
.mpe-syntax--source.mpe-syntax--regexp,
.mpe-syntax--string.mpe-syntax--regexp {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #183691;
}
.mpe-syntax--string.mpe-syntax--regexp.mpe-syntax--character-class,
.mpe-syntax--string.mpe-syntax--regexp .mpe-syntax--constant.mpe-syntax--character.mpe-syntax--escape,
.mpe-syntax--string.mpe-syntax--regexp .mpe-syntax--source.mpe-syntax--ruby.mpe-syntax--embedded,
.mpe-syntax--string.mpe-syntax--regexp .mpe-syntax--string.mpe-syntax--regexp.mpe-syntax--arbitrary-repitition {
  color: #183691;
}
.mpe-syntax--string.mpe-syntax--regexp .mpe-syntax--constant.mpe-syntax--character.mpe-syntax--escape {
  font-weight: bold;
  color: #63a35c;
}
.mpe-syntax--support.mpe-syntax--constant {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #0086b3;
}
.mpe-syntax--support.mpe-syntax--variable {
  color: #0086b3;
}
.mpe-syntax--meta.mpe-syntax--module-reference {
  color: #0086b3;
}
.mpe-syntax--markup.mpe-syntax--list {
  color: #693a17;
}
.mpe-syntax--markup.mpe-syntax--heading,
.mpe-syntax--markup.mpe-syntax--heading .mpe-syntax--entity.mpe-syntax--name {
  font-weight: bold;
  color: #1d3e81;
}
.mpe-syntax--markup.mpe-syntax--quote {
  color: #008080;
}
.mpe-syntax--markup.mpe-syntax--italic {
  font-style: italic;
  color: #333;
}
.mpe-syntax--markup.mpe-syntax--bold {
  font-weight: bold;
  color: #333;
}
.mpe-syntax--markup.mpe-syntax--raw {
  font-weight: normal;
  font-style: normal;
  text-decoration: none;
  color: #0086b3;
}
.mpe-syntax--markup.mpe-syntax--deleted,
.mpe-syntax--meta.mpe-syntax--diff.mpe-syntax--header.mpe-syntax--from-file,
.mpe-syntax--punctuation.mpe-syntax--definition.mpe-syntax--deleted {
  background-color: #ffecec;
  color: #bd2c00;
}
.mpe-syntax--markup.mpe-syntax--inserted,
.mpe-syntax--meta.mpe-syntax--diff.mpe-syntax--header.mpe-syntax--to-file,
.mpe-syntax--punctuation.mpe-syntax--definition.mpe-syntax--inserted {
  background-color: #eaffea;
  color: #55a532;
}
.mpe-syntax--markup.mpe-syntax--changed,
.mpe-syntax--punctuation.mpe-syntax--definition.mpe-syntax--changed {
  background-color: #ffe3b4;
  color: #ef9700;
}
.mpe-syntax--markup.mpe-syntax--ignored,
.mpe-syntax--markup.mpe-syntax--untracked {
  color: #d8d8d8;
  background-color: #808080;
}
.mpe-syntax--meta.mpe-syntax--diff.mpe-syntax--range {
  color: #795da3;
  font-weight: bold;
}
.mpe-syntax--meta.mpe-syntax--diff.mpe-syntax--header {
  color: #0086b3;
}
.mpe-syntax--meta.mpe-syntax--separator {
  font-weight: bold;
  color: #1d3e81;
}
.mpe-syntax--meta.mpe-syntax--output {
  color: #1d3e81;
}
.mpe-syntax--brackethighlighter.mpe-syntax--tag,
.mpe-syntax--brackethighlighter.mpe-syntax--curly,
.mpe-syntax--brackethighlighter.mpe-syntax--round,
.mpe-syntax--brackethighlighter.mpe-syntax--square,
.mpe-syntax--brackethighlighter.mpe-syntax--angle,
.mpe-syntax--brackethighlighter.mpe-syntax--quote {
  color: #595e62;
}
.mpe-syntax--brackethighlighter.mpe-syntax--unmatched {
  color: #b52a1d;
}
.mpe-syntax--sublimelinter.mpe-syntax--mark.mpe-syntax--error {
  color: #b52a1d;
}
.mpe-syntax--sublimelinter.mpe-syntax--mark.mpe-syntax--warning {
  color: #ed6a43;
}
.mpe-syntax--sublimelinter.mpe-syntax--gutter-mark {
  color: #c0c0c0;
}
.mpe-syntax--constant.mpe-syntax--other.mpe-syntax--reference.mpe-syntax--link,
.mpe-syntax--string.mpe-syntax--other.mpe-syntax--link {
  color: #183691;
  text-decoration: underline;
}
.markdown-preview-enhanced {
  font-family: "Helvetica Neue", Helvetica, "Segoe UI", Arial, freesans, sans-serif;
  font-size: 16px;
  line-height: 1.6;
  color: #333;
  background-color: #fff;
  overflow: initial;
  margin: 10px 13px 10px 13px;
  padding: 2em;
  box-sizing: border-box;
  word-wrap: break-word;
}
.markdown-preview-enhanced > :first-child {
  margin-top: 0;
}
.markdown-preview-enhanced[is="space-pen-div"] {
  width: 100%;
  margin: 0;
  z-index: 999;
  overflow: scroll;
  font-size: 16px;
  display: block;
  position: absolute;
}
.markdown-preview-enhanced h1,
.markdown-preview-enhanced h2,
.markdown-preview-enhanced h3,
.markdown-preview-enhanced h4,
.markdown-preview-enhanced h5,
.markdown-preview-enhanced h6 {
  line-height: 1.2;
  margin-top: 1em;
  margin-bottom: 16px;
  color: #000000;
}
.markdown-preview-enhanced h1 {
  font-size: 2.25em;
  font-weight: 300;
  padding-bottom: 0.3em;
  border-bottom: 1px solid #d6d6d6;
}
.markdown-preview-enhanced h2 {
  font-size: 1.75em;
  font-weight: 400;
  padding-bottom: 0.3em;
  border-bottom: 1px solid #d6d6d6;
}
.markdown-preview-enhanced h3 {
  font-size: 1.5em;
  font-weight: 500;
}
.markdown-preview-enhanced h4 {
  font-size: 1.25em;
  font-weight: 600;
}
.markdown-preview-enhanced h5 {
  font-size: 1.1em;
  font-weight: 600;
}
.markdown-preview-enhanced h6 {
  font-size: 1.0em;
  font-weight: 600;
}
.markdown-preview-enhanced h1,
.markdown-preview-enhanced h2,
.markdown-preview-enhanced h3,
.markdown-preview-enhanced h4,
.markdown-preview-enhanced h5 {
  font-weight: 600;
}
.markdown-preview-enhanced h5 {
  font-size: 1em;
}
.markdown-preview-enhanced h6 {
  color: #5c5c5c;
}
.markdown-preview-enhanced h1,
.markdown-preview-enhanced h2 {
  border-bottom: 1px solid #d6d6d6;
}
.markdown-preview-enhanced strong {
  color: #000000;
}
.markdown-preview-enhanced del {
  color: #5c5c5c;
}
.markdown-preview-enhanced a:not([href]) {
  color: inherit;
  text-decoration: none;
}
.markdown-preview-enhanced a {
  color: #08c;
  text-decoration: none;
}
.markdown-preview-enhanced a:hover {
  color: #0050a3;
  text-decoration: none;
}
.markdown-preview-enhanced img,
.markdown-preview-enhanced svg {
  max-width: 100%;
}
.markdown-preview-enhanced > p {
  margin-top: 0;
  margin-bottom: 16px;
  word-wrap: break-word;
}
.markdown-preview-enhanced > ul,
.markdown-preview-enhanced > ol {
  margin-bottom: 16px;
}
.markdown-preview-enhanced ul,
.markdown-preview-enhanced ol {
  padding-left: 2em;
}
.markdown-preview-enhanced ul.no-list,
.markdown-preview-enhanced ol.no-list {
  padding: 0;
  list-style-type: none;
}
.markdown-preview-enhanced ul ul,
.markdown-preview-enhanced ul ol,
.markdown-preview-enhanced ol ol,
.markdown-preview-enhanced ol ul {
  margin-top: 0;
  margin-bottom: 0;
}
.markdown-preview-enhanced li {
  margin-bottom: 0;
}
.markdown-preview-enhanced li.task-list-item {
  list-style: none;
}
.markdown-preview-enhanced li > p {
  margin-top: 0;
  margin-bottom: 0;
}
.markdown-preview-enhanced .task-list-item-checkbox {
  margin: 0 0.2em 0.25em -1.6em;
  vertical-align: middle;
}
.markdown-preview-enhanced .task-list-item-checkbox:hover {
  cursor: pointer;
}
.markdown-preview-enhanced blockquote {
  margin: 16px 0;
  font-size: inherit;
  padding: 0 15px;
  color: #5c5c5c;
  border-left: 4px solid #d6d6d6;
}
.markdown-preview-enhanced blockquote > :first-child {
  margin-top: 0;
}
.markdown-preview-enhanced blockquote > :last-child {
  margin-bottom: 0;
}
.markdown-preview-enhanced hr {
  height: 4px;
  margin: 32px 0;
  background-color: #d6d6d6;
  border: 0 none;
}
.markdown-preview-enhanced table {
  margin: 10px 0 15px 0;
  border-collapse: collapse;
  border-spacing: 0;
  display: block;
  width: 100%;
  overflow: auto;
  word-break: normal;
  word-break: keep-all;
}
.markdown-preview-enhanced table th {
  font-weight: bold;
  color: #000000;
}
.markdown-preview-enhanced table td,
.markdown-preview-enhanced table th {
  border: 1px solid #d6d6d6;
  padding: 6px 13px;
}
.markdown-preview-enhanced dl {
  padding: 0;
}
.markdown-preview-enhanced dl dt {
  padding: 0;
  margin-top: 16px;
  font-size: 1em;
  font-style: italic;
  font-weight: bold;
}
.markdown-preview-enhanced dl dd {
  padding: 0 16px;
  margin-bottom: 16px;
}
.markdown-preview-enhanced code {
  font-family: Menlo, Monaco, Consolas, 'Courier New', monospace;
  font-size: 0.85em !important;
  color: #000000;
  background-color: #f0f0f0;
  border-radius: 3px;
  padding: 0.2em 0;
}
.markdown-preview-enhanced code::before,
.markdown-preview-enhanced code::after {
  letter-spacing: -0.2em;
  content: "\00a0";
}
.markdown-preview-enhanced pre > code {
  padding: 0;
  margin: 0;
  font-size: 0.85em !important;
  word-break: normal;
  white-space: pre;
  background: transparent;
  border: 0;
}
.markdown-preview-enhanced .highlight {
  margin-bottom: 16px;
}
.markdown-preview-enhanced .highlight pre,
.markdown-preview-enhanced pre {
  font-family: Menlo, Monaco, Consolas, 'Courier New', monospace;
  padding: 16px;
  overflow: auto;
  font-size: 0.85em !important;
  line-height: 1.45;
  color: #333;
  background-color: #f0f0f0 !important;
  border: #d6d6d6;
  border-radius: 3px;
}
.markdown-preview-enhanced .highlight pre {
  margin-bottom: 0;
  word-break: normal;
}
.markdown-preview-enhanced pre {
  word-wrap: break-word;
  white-space: normal;
  word-break: break-all;
}
.markdown-preview-enhanced pre .section {
  opacity: 1;
}
.markdown-preview-enhanced pre code,
.markdown-preview-enhanced pre tt {
  display: inline;
  max-width: initial;
  padding: 0;
  margin: 0;
  overflow: initial;
  line-height: inherit;
  word-wrap: normal;
  background-color: transparent;
  border: 0;
}
.markdown-preview-enhanced pre code:before,
.markdown-preview-enhanced pre tt:before,
.markdown-preview-enhanced pre code:after,
.markdown-preview-enhanced pre tt:after {
  content: normal;
}
.markdown-preview-enhanced p,
.markdown-preview-enhanced blockquote,
.markdown-preview-enhanced ul,
.markdown-preview-enhanced ol,
.markdown-preview-enhanced dl,
.markdown-preview-enhanced pre {
  margin-top: 0;
  margin-bottom: 16px;
}
.markdown-preview-enhanced.markdown-preview-enhanced pre {
  margin: 16px 0;
  padding: 1em;
  font-size: .92em;
  border-radius: 3px;
  background-color: #f5f5f5;
}
.markdown-preview-enhanced kbd {
  color: #000000;
  border: 1px solid #d6d6d6;
  border-bottom: 2px solid #c7c7c7;
  padding: 2px 4px;
  background-color: #f0f0f0;
  border-radius: 3px;
}
.markdown-preview-enhanced .pagebreak,
.markdown-preview-enhanced .newpage {
  page-break-before: always;
}
@media screen and (min-width: 914px) {
  .markdown-preview-enhanced {
    width: 980px;
    margin: 10px auto;
    background: #fff;
  }
}
@media screen and (max-width: 400px) {
  .markdown-preview-enhanced {
    font-size: 14px;
    margin: 0 auto;
    padding: 15px;
  }
}
@media print {
  .markdown-preview-enhanced {
    background-color: #fff;
  }
  .markdown-preview-enhanced h1,
  .markdown-preview-enhanced h2,
  .markdown-preview-enhanced h3,
  .markdown-preview-enhanced h4,
  .markdown-preview-enhanced h5,
  .markdown-preview-enhanced h6 {
    color: #000000;
    page-break-after: avoid;
  }
  .markdown-preview-enhanced blockquote {
    color: #5c5c5c;
  }
  .markdown-preview-enhanced table,
  .markdown-preview-enhanced pre {
    page-break-inside: avoid;
  }
  .markdown-preview-enhanced table {
    display: table;
  }
  .markdown-preview-enhanced img {
    display: block;
    max-width: 100%;
    max-height: 100%;
  }
  .markdown-preview-enhanced pre,
  .markdown-preview-enhanced code {
    word-wrap: break-word;
    white-space: normal;
  }
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk {
  position: relative;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .output-div {
  overflow-x: auto;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .output-div svg {
  display: block;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk pre {
  cursor: text;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .btn-group {
  position: absolute;
  right: 0;
  top: 0;
  display: none;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .btn-group .run-btn,
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .btn-group .run-all-btn {
  float: right;
  margin-left: 4px;
  border-radius: 3px;
  font-size: 0.8em;
  color: #eee;
  background-color: #528bff;
  background-image: none;
  border: none;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .btn-group .run-btn:hover,
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .btn-group .run-all-btn:hover {
  background-color: #4b7fe8;
  cursor: pointer;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk:hover .btn-group {
  display: block;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk .status {
  position: absolute;
  right: 0;
  top: 0;
  font-size: 0.85em;
  color: inherit;
  padding: 2px 6px;
  background-color: rgba(0, 0, 0, 0.04);
  display: none;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk.running .btn-group {
  display: none;
}
.markdown-preview-enhanced[is="space-pen-div"] .code-chunk.running .status {
  display: block;
}
.markdown-preview-enhanced[is="space-pen-div"] .back-to-top-btn,
.markdown-preview-enhanced[is="space-pen-div"] .refresh-btn {
  position: fixed;
  display: none;
  right: 24px;
  top: 54px;
}
.markdown-preview-enhanced[is="space-pen-div"] .back-to-top-btn {
  right: 72px;
}
.markdown-preview-enhanced[is="space-pen-div"]:hover .back-to-top-btn,
.markdown-preview-enhanced[is="space-pen-div"]:hover .refresh-btn {
  display: block;
  opacity: 0.4;
}
.markdown-preview-enhanced[is="space-pen-div"]:hover .back-to-top-btn:hover,
.markdown-preview-enhanced[is="space-pen-div"]:hover .refresh-btn:hover {
  opacity: 1.0;
}
.markdown-preview-enhanced:not([is="space-pen-div"]) .code-chunk .btn-group {
  display: none;
}
.markdown-preview-enhanced:not([is="space-pen-div"]) .code-chunk .status {
  display: none;
}
.markdown-preview-enhanced:not([is="space-pen-div"]) .back-to-top-btn {
  display: none;
}
/*
 * Reveal.js styles
 */
[data-presentation-preview-mode] {
  background-color: #f4f4f4;
}
[data-presentation-preview-mode][data-use-github-style] {
  background-color: #f4f4f4;
}
[data-presentation-preview-mode] .preview-slides {
  width: 100%;
}
[data-presentation-preview-mode] .preview-slides .slide {
  position: relative;
  background-color: #fff !important;
  padding: 2em !important;
  margin-bottom: 12px;
  text-align: left !important;
  display: flex;
  align-items: center;
  border: 1px solid #e6e6e6;
  box-shadow: 0px 0px 16px 4px #eeeeee;
  font-size: 24px;
}
[data-presentation-preview-mode] .preview-slides .slide h1,
[data-presentation-preview-mode] .preview-slides .slide h2,
[data-presentation-preview-mode] .preview-slides .slide h3,
[data-presentation-preview-mode] .preview-slides .slide h4,
[data-presentation-preview-mode] .preview-slides .slide h5,
[data-presentation-preview-mode] .preview-slides .slide h6 {
  margin-top: 0;
}
[data-presentation-preview-mode] .preview-slides .slide .background-video {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
}
[data-presentation-preview-mode] .preview-slides .slide .background-iframe,
[data-presentation-preview-mode] .preview-slides .slide .background-iframe-overlay {
  position: absolute;
  width: 100%;
  height: 100%;
  left: 0;
  top: 0;
  border: none;
  z-index: 1;
}
[data-presentation-preview-mode] .preview-slides .slide .background-iframe-overlay {
  z-index: 2;
}
[data-presentation-preview-mode][data-use-github-style] .slide {
  background-color: #fff !important;
}
[data-presentation-preview-mode][data-use-github-style] h1,
[data-presentation-preview-mode][data-use-github-style] h2,
[data-presentation-preview-mode][data-use-github-style] h3,
[data-presentation-preview-mode][data-use-github-style] h4,
[data-presentation-preview-mode][data-use-github-style] h5,
[data-presentation-preview-mode][data-use-github-style] h6 {
  margin-top: 0;
}
[data-presentation-preview-mode] section {
  display: block;
  width: 100%;
  transform-style: preserve-3d;
  font-size: 100%;
  font: inherit;
  z-index: 100;
}
.markdown-preview-enhanced[data-presentation-mode] {
  font-size: 24px;
  width: 100%;
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
.markdown-preview-enhanced[data-presentation-mode] h1,
.markdown-preview-enhanced[data-presentation-mode] h2,
.markdown-preview-enhanced[data-presentation-mode] h3,
.markdown-preview-enhanced[data-presentation-mode] h4,
.markdown-preview-enhanced[data-presentation-mode] h5,
.markdown-preview-enhanced[data-presentation-mode] h6 {
  margin-top: 0;
}
.markdown-preview-enhanced[data-presentation-mode] strong {
  font-weight: bold;
}
.markdown-preview-enhanced[data-presentation-mode]::-webkit-scrollbar {
  display: none;
}
.markdown-preview-enhanced .slides {
  text-align: left !important;
}

    </style>

    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.7.1/katex.min.css">

    
  </head>
  <body class="markdown-preview-enhanced "
      >

  <h2 id="change-history">Change History</h2>
<table>
<thead>
<tr><th>Date</th><th>Author</th><th>Version</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>Mar 13 2017</td><td>eBao - PBU Life</td><td>0.0.1</td><td>Initial version</td></tr>
</tbody>
</table>
<h3 id="a-nameintro10-introduction-a"><a name="intro">1.0 Introduction   </a></h3>
<p>The proposed eBao Cloud services for life insurance have been documented using the OpenApi Specification (aka Swagger). However, the listing of the available services by themselves can be hard to understand by itself, as it does not have the context on how the services should be used. Hence, a more practical approach would be to demonstrate how the services could be used when building front-end client applications.</p>
<p>Given the above, the objective of this document is to explore the various scenarios in which the services can be leveraged to build front-end client applications quicker. The currently available services are targeted at the sales cycle for life insurance products.</p>
<p>There are a number of activities in the insurance product sales cycle and the services are organized along the same lines.</p>
<ul>
<li><p>Contact / Prospect</p></li>
<li><p>Fact Find (Financial Needs Analysis aka FNA</p></li>
<li><p>Quotation</p></li>
<li><p>Proposal</p></li>
<li><p>Submission</p></li>
</ul>
<p>To support these activities, there are a number of primary business objects, namely:</p>
<ul>
<li><p>Prospects</p></li>
<li><p>Insurers</p></li>
<li><p>Packages</p></li>
<li><p>Products</p></li>
<li><p>FNAs</p></li>
<li><p>Quotes</p></li>
<li><p>Proposals</p></li>
<li><p>Submissions</p></li>
</ul>
<p>At the present time, we are excluding Activity Tracking as it is deemed that this is not insurance specific and the application developers can use other solutions.</p>
<p>This document covers the use cases for the Prospects domain.</p>
<h3 id="a-nameassumptions20-assumptions-constraintsa"><a name="assumptions">2.0 Assumptions &amp; Constraints</a></h3>
<p>It is assumed that tied agents or brokers will use the applications built. In addition, these applications are targeted at the desktop browsers as well as mobile web applications or mobile applications.</p>
<h3 id="a-nameprospects30-prospects-domaina"><a name="prospects">3.0 Prospects domain</a></h3>
<h4 id="31-use-cases">3.1 Use Cases</h4>
<p>For the sales activities around the prospect domain, we expect that there is not much difference between how the brokers and agents work. So, how do we create and update prospects and how much information do we have about the prospect? Possibilities include:</p>
<ul>
<li><p>Prospects are manually created</p></li>
<li><p>The contact details are copied from the mobile phone or third-party application</p></li>
<li><p>In the case of agents, the prospect could be “pushed” from the insurer (e.g. there was a road show and some people left their business card for follow up)</p></li>
</ul>
<p>The secondary question is how much information does the agent/broker have about the prospect and how much information does the agent/broker want to save?</p>
<ul>
<li><p>The agent/broker starts with minimal information and they progressively get more information with each subsequent interaction</p></li>
<li><p>The agent/broker are able to get very detailed information from the prospect, as the prospect is ready for a quotation or proposal.</p></li>
</ul>
<p>On the question of how much information should we keep, at this point in time, our expectation is that the sales intermediary (agent/broker) would keep information that would ease the downstream activities, i.e. FNA, Quotation &amp; Proposal. There could be other information that would be useful to managing the relationship with the prospect, and these can be accommodated using the extension fields, i.e. these would be considered as part of local customizations. There is also the consideration about how much information the intermediary is willing to share, i.e. the expectation is that they would <strong>not</strong> be willing to enter in information that does not help them in the downstream activities.</p>
<p>Based on the above, we anticipate the front-end application would have the following capabilities:</p>
<ul>
<li><p>Manual creation of prospect record</p>
<ul>
<li><p>We expect that the front-end application will have UIs built to allow for the maintenance of the prospect information.</p></li>
<li><p>Defaulting values to reduce data entry and errors</p>
<ul>
<li><p>On mobile devices, a possible option is to import the prospect data from the device contacts. This is under the control of the front-end application to default the relevant fields to the prospect maintenance screen. With the imported information, the prospect record can be created using the cloud API.</p></li>
<li><p>Yet another possibility is the front-end application is part of a larger suite of applications (e.g. CRM) and the information about the prospect can be “copied” from third-party services. This function is also under the control of the front-end application, and in a similar fashion, the prospect record can then be created using the eBao Cloud services.</p></li>
</ul></li>
<li><p>The availability of the prospect information</p>
<ul>
<li><p>We expect that there will be cases where the prospect may be prepared to provide more information, as they would like to get a quotation or submit a proposal. In other cases, only minimal information may be available as the intermediary has only a business card. Additional information is added with each interaction that the intermediary has with the prospect. As such the cloud service must allow for creation of prospects with only minimal information, probably name, mobile number, and gender.</p></li>
<li><p>However, such a prospect record would not be useful for the downstream insurance activities, e.g. quotation or proposal entry. As a result, there is a need to provide a cloud service to do “lazy” validation on the prospect record when the prospect record is used for the downstream insurance processes, e.g. to check on the eligibility of the prospect for a quotation. (Please refer to the quotation domain for the usage of this service)</p></li>
<li><p>Due to the progressive nature of the prospect information, we expect the front-end application to organize the prospect information into various sections e.g. basic information, address information, personal information and family information. Basic information would include information required for a quote, whereas personal information and address information is used for proposals and FNAs. Family information is useful for third party quotation / proposals. The relevant sections of the prospect record are updated as the information become available.</p></li>
</ul></li>
</ul></li>
<li><p>Prospect records are assigned by the insurer</p>
<ul>
<li><p>One possible manifestation of this functionality is that upon login to the front-end app, the user (agent in this case) is notified via a dashboard or popup that there are prospects to be assigned to him/her.</p></li>
<li><p>The user acknowledges and the front-end app will download the list of prospect assignments for previewing. The user may accept in bulk or selectively (as there are usually obligations that the agent needs to fulfill before the prospect is assigned to them).</p></li>
<li><p>The front-end app will then trigger the cloud API for bulk creation of the selected prospects under the agent.</p></li>
<li><p>If we look at this transaction from a different perspective, i.e. that of the insurer, then we would need to provide a cloud service to upload the list of prospects into the platform. This would be a bulk transaction for the assignment of prospects. These assignments will have an expiry date i.e. the intermediaries must take up with assignment before the expiry date.</p></li>
<li><p>A separate cloud service would also be required to get a list of the prospects “not taken up” at the end of the assignment period, so that they could be re-assigned.</p></li>
</ul></li>
</ul>
<h4 id="32-sequence-diagrams">3.2 Sequence Diagrams</h4>
<p>Based on the above, let us look at how the eBao Cloud services can be leveraged by a front-end application to allow for the maintenance of prospect information.</p>
<h5 id="321-manual-creation-of-prospects">3.2.1 Manual creation of prospects</h5>
<p>The intermediary wants to create a new prospects and starts by checking to see if the prospect (e.g. Albert) already exists. The search prospects UI is used to search the prospects database. Upon finding that the prospect record does not exist, the intermediary decides to add a new prospect. The basic information panel is presented by the front-end application. The user then enters the minimum information required to create a new prospect i.e. Name, Gender, Mobile Number.  The user then taps on the save button in the front-end application.  A message is presented to notify that the prospect record has been successfully created.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="530px" preserveaspectratio="none" style="width:905px;height:530px;" version="1.1" viewbox="0 0 905 530" width="905px" zoomandpan="magnify"><defs><filter height="300%" id="fmum82u" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fmum82u)" height="309.7266" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="337.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fmum82u)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="847.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fmum82u)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="847.5" y="352.9727"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="445.5254"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="342" x2="342" y1="86.4883" y2="445.5254"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="852.5" x2="852.5" y1="86.4883" y2="445.5254"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#fmum82u)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#fmum82u)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="458.0605">User</text><ellipse cx="26.5" cy="471.0137" fill="#FEFECE" filter="url(#fmum82u)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,479.0137 L26.5,506.0137 M13.5,487.0137 L39.5,487.0137 M26.5,506.0137 L13.5,521.0137 M26.5,506.0137 L39.5,521.0137 " fill="#FEFECE" filter="url(#fmum82u)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#fmum82u)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="300" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="307" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#fmum82u)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="300" y="444.5254"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="307" y="465.0605">Front End</text><rect fill="#FEFECE" filter="url(#fmum82u)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="804.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="811.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fmum82u)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="804.5" y="444.5254"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="811.5" y="465.0605">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fmum82u)" height="309.7266" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="337.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fmum82u)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="847.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fmum82u)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="847.5" y="352.9727"></rect><polygon fill="#A80036" points="325.5,113.4883,335.5,117.4883,325.5,121.4883,329.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="331.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="107" x="33.5" y="113.0566">Search prospects</text><polygon fill="#A80036" points="835.5,142.7988,845.5,146.7988,835.5,150.7988,839.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="347.5" x2="841.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="347" x="354.5" y="142.3672">GET /prospects?filter=prospectName*startsWith*Albert</text><polygon fill="#A80036" points="358.5,187.1094,348.5,191.1094,358.5,195.1094,354.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="352.5" x2="851.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="364.5" y="171.6777">HTTP 200</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="110" x="364.5" y="186.9883">{ok:true, value: []}</text><polygon fill="#A80036" points="37.5,216.7305,27.5,220.7305,37.5,224.7305,33.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="336.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="125" x="43.5" y="216.2988">No prospects found</text><polygon fill="#A80036" points="325.5,246.041,335.5,250.041,325.5,254.041,329.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="331.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="86" x="33.5" y="245.6094">New prospect</text><polygon fill="#A80036" points="37.5,275.3516,27.5,279.3516,37.5,283.3516,33.5,279.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="336.5" y1="279.3516" y2="279.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="159" x="43.5" y="274.9199">Display contact UI (Basic)</text><polygon fill="#A80036" points="325.5,304.6621,335.5,308.6621,325.5,312.6621,329.5,308.6621" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="331.5" y1="308.6621" y2="308.6621"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="287" x="33.5" y="304.2305">Enter name, gender, mobile number. Tap Save</text><polygon fill="#A80036" points="835.5,348.9727,845.5,352.9727,835.5,356.9727,839.5,352.9727" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="347.5" x2="841.5" y1="352.9727" y2="352.9727"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="112" x="354.5" y="333.541">POST /prospects/</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="481" x="354.5" y="348.8516">{prospectName: 'Albert Tan', gender: 'Male', mobileNumber: '+8678928292' }</text><polygon fill="#A80036" points="358.5,393.5938,348.5,397.5938,358.5,401.5938,354.5,397.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="352.5" x2="851.5" y1="397.5938" y2="397.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="364.5" y="378.1621">HTTP 200</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="423" x="364.5" y="393.4727">{ ok: true, value: {prospectId:10001, prospectName:'Albert Tan',....}}</text><polygon fill="#A80036" points="37.5,423.2148,27.5,427.2148,37.5,431.2148,33.5,427.2148" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="341.5" y1="427.2148" y2="427.2148"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="186" x="43.5" y="422.7832">Prospect created successfully</text></g></svg></div>
<p>If the client application provided insufficient data to create the prospect record, the cloud API would return an error response instead e.g. if the mobile number if not provided in the request to create a new prospect</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="530px" preserveaspectratio="none" style="width:919px;height:530px;" version="1.1" viewbox="0 0 919 530" width="919px" zoomandpan="magnify"><defs><filter height="300%" id="fg3689l" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fg3689l)" height="309.7266" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="234.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fg3689l)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="861.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fg3689l)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="861.5" y="352.9727"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="445.5254"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="239" x2="239" y1="86.4883" y2="445.5254"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="866.5" x2="866.5" y1="86.4883" y2="445.5254"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#fg3689l)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#fg3689l)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="458.0605">User</text><ellipse cx="26.5" cy="471.0137" fill="#FEFECE" filter="url(#fg3689l)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,479.0137 L26.5,506.0137 M13.5,487.0137 L39.5,487.0137 M26.5,506.0137 L13.5,521.0137 M26.5,506.0137 L39.5,521.0137 " fill="#FEFECE" filter="url(#fg3689l)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#fg3689l)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="197" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="204" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#fg3689l)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="197" y="444.5254"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="204" y="465.0605">Front End</text><rect fill="#FEFECE" filter="url(#fg3689l)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="818.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="825.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fg3689l)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="818.5" y="444.5254"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="825.5" y="465.0605">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fg3689l)" height="309.7266" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="234.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fg3689l)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="861.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fg3689l)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="861.5" y="352.9727"></rect><polygon fill="#A80036" points="222.5,113.4883,232.5,117.4883,222.5,121.4883,226.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="228.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="107" x="33.5" y="113.0566">Search prospects</text><polygon fill="#A80036" points="849.5,142.7988,859.5,146.7988,849.5,150.7988,853.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="244.5" x2="855.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="347" x="251.5" y="142.3672">GET /prospects?filter=prospectName*startsWith*Albert</text><polygon fill="#A80036" points="255.5,187.1094,245.5,191.1094,255.5,195.1094,251.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="249.5" x2="865.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="261.5" y="171.6777">HTTP 200</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="110" x="261.5" y="186.9883">{ok:true, value: []}</text><polygon fill="#A80036" points="37.5,216.7305,27.5,220.7305,37.5,224.7305,33.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="233.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="125" x="43.5" y="216.2988">No prospects found</text><polygon fill="#A80036" points="222.5,246.041,232.5,250.041,222.5,254.041,226.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="228.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="86" x="33.5" y="245.6094">New prospect</text><polygon fill="#A80036" points="37.5,275.3516,27.5,279.3516,37.5,283.3516,33.5,279.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="233.5" y1="279.3516" y2="279.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="159" x="43.5" y="274.9199">Display contact UI (Basic)</text><polygon fill="#A80036" points="222.5,304.6621,232.5,308.6621,222.5,312.6621,226.5,308.6621" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="228.5" y1="308.6621" y2="308.6621"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="184" x="33.5" y="304.2305">Enter name, gender. Tap Save</text><polygon fill="#A80036" points="849.5,348.9727,859.5,352.9727,849.5,356.9727,853.5,352.9727" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="244.5" x2="855.5" y1="352.9727" y2="352.9727"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="112" x="251.5" y="333.541">POST /prospects/</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="272" x="251.5" y="348.8516">{prospectName: 'Albert Tan', gender: 'Male'}</text><polygon fill="#A80036" points="255.5,393.5938,245.5,397.5938,255.5,401.5938,251.5,397.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="249.5" x2="865.5" y1="397.5938" y2="397.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="261.5" y="378.1621">HTTP 400</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="593" x="261.5" y="393.4727">{ ok: false, value: {code: 400, message: "Mobile number is required.", fields: "mobileNumber" }}</text><polygon fill="#A80036" points="37.5,423.2148,27.5,427.2148,37.5,431.2148,33.5,427.2148" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="238.5" y1="427.2148" y2="427.2148"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="165" x="43.5" y="422.7832">Mobile number is required</text></g></svg></div>
<p>Please note that the response HTTP status code is 400 which means that this is a user data error.</p>
<p>A slight variation to the scenario is where the the prospect data is imported from the mobile device or from a third party service (e.g. CRM). In such a scenario, the front-end client application will need to implement additional functionality for the import. However, there is no impact to the eBao cloud service. The sequence diagram may look like the following:</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="630px" preserveaspectratio="none" style="width:1097px;height:630px;" version="1.1" viewbox="0 0 1097 630" width="1097px" zoomandpan="magnify"><defs><filter height="300%" id="f47xqx0" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="410.6582" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="330.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="1039.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="1039.5" y="453.9043"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="546.457"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="335" x2="335" y1="86.4883" y2="546.457"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="1044.5" x2="1044.5" y1="86.4883" y2="546.457"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#f47xqx0)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#f47xqx0)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="558.9922">User</text><ellipse cx="26.5" cy="571.9453" fill="#FEFECE" filter="url(#f47xqx0)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,579.9453 L26.5,606.9453 M13.5,587.9453 L39.5,587.9453 M26.5,606.9453 L13.5,621.9453 M26.5,606.9453 L39.5,621.9453 " fill="#FEFECE" filter="url(#f47xqx0)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#f47xqx0)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="293" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="300" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#f47xqx0)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="293" y="545.457"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="300" y="565.9922">Front End</text><rect fill="#FEFECE" filter="url(#f47xqx0)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="996.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="1003.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#f47xqx0)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="996.5" y="545.457"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="1003.5" y="565.9922">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="410.6582" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="330.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="1039.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#f47xqx0)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="1039.5" y="453.9043"></rect><polygon fill="#A80036" points="318.5,113.4883,328.5,117.4883,318.5,121.4883,322.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="324.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="107" x="33.5" y="113.0566">Search prospects</text><polygon fill="#A80036" points="1027.5,142.7988,1037.5,146.7988,1027.5,150.7988,1031.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="340.5" x2="1033.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="347" x="347.5" y="142.3672">GET /prospects?filter=prospectName*startsWith*Albert</text><polygon fill="#A80036" points="351.5,187.1094,341.5,191.1094,351.5,195.1094,347.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="345.5" x2="1043.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="357.5" y="171.6777">HTTP 200</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="110" x="357.5" y="186.9883">{ok:true, value: []}</text><polygon fill="#A80036" points="37.5,216.7305,27.5,220.7305,37.5,224.7305,33.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="329.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="125" x="43.5" y="216.2988">No prospects found</text><polygon fill="#A80036" points="318.5,246.041,328.5,250.041,318.5,254.041,322.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="324.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="86" x="33.5" y="245.6094">New prospect</text><polygon fill="#A80036" points="37.5,275.3516,27.5,279.3516,37.5,283.3516,33.5,279.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="329.5" y1="279.3516" y2="279.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="159" x="43.5" y="274.9199">Display contact UI (Basic)</text><polygon fill="#A80036" points="318.5,304.6621,328.5,308.6621,318.5,312.6621,322.5,308.6621" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="324.5" y1="308.6621" y2="308.6621"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="219" x="33.5" y="304.2305">Tap on import contact "Albert Tan"</text><line style="stroke: #A80036; stroke-width: 1.0;" x1="340.5" x2="382.5" y1="338.2832" y2="338.2832"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="382.5" x2="382.5" y1="338.2832" y2="351.2832"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="341.5" x2="382.5" y1="351.2832" y2="351.2832"></line><polygon fill="#A80036" points="351.5,347.2832,341.5,351.2832,351.5,355.2832,347.5,351.2832" style="stroke: #A80036; stroke-width: 1.0;"></polygon><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="345" x="347.5" y="333.541">Default the prospect values (name and mobile number)</text><polygon fill="#A80036" points="37.5,376.2832,27.5,380.2832,37.5,384.2832,33.5,380.2832" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="329.5" y1="380.2832" y2="380.2832"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="178" x="43.5" y="375.8516">Display the defaulted values</text><polygon fill="#A80036" points="318.5,405.5938,328.5,409.5938,318.5,413.5938,322.5,409.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="324.5" y1="409.5938" y2="409.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="280" x="33.5" y="405.1621">Select the gender for the prospect. Tap save.</text><polygon fill="#A80036" points="1027.5,449.9043,1037.5,453.9043,1027.5,457.9043,1031.5,453.9043" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="340.5" x2="1033.5" y1="453.9043" y2="453.9043"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="112" x="347.5" y="434.4727">POST /prospects/</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="680" x="347.5" y="449.7832">{prospectName: 'Albert Tan', gender: 'Male', mobileNumber: +861788912990, email: 'albert200@gmail.com'}</text><polygon fill="#A80036" points="351.5,494.5254,341.5,498.5254,351.5,502.5254,347.5,498.5254" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="345.5" x2="1043.5" y1="498.5254" y2="498.5254"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="61" x="357.5" y="479.0938">HTTP 200</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="423" x="357.5" y="494.4043">{ ok: true, value: {prospectId:10001, prospectName:'Albert Tan',....}}</text><polygon fill="#A80036" points="37.5,524.1465,27.5,528.1465,37.5,532.1465,33.5,528.1465" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="334.5" y1="528.1465" y2="528.1465"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="186" x="43.5" y="523.7148">Prospect created successfully</text></g></svg></div>
<h5 id="322-update-of-prospect-information">3.2.2 Update of prospect information</h5>
<p>Continuing with the prospect, the intermediary has met up with Albert and he has agreed to a provide additional information about himself so that the intermediary can prepare a quotation for him. Since it is only for a quotation, only the basic information is required. The smoker status, occupation and birth date information was provided. The intermediary uses the front-end application to retrieve the prospect document for Albert Tan, so that the additional information can be updated into the prospect record.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="722px" preserveaspectratio="none" style="width:849px;height:722px;" version="1.1" viewbox="0 0 849 722" width="849px" zoomandpan="magnify"><defs><filter height="300%" id="f4lggiv" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="502.2109" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="321.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="250.041"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="382.5938"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="545.8359"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="638.0098"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="326" x2="326" y1="86.4883" y2="638.0098"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="796.5" x2="796.5" y1="86.4883" y2="638.0098"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#f4lggiv)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#f4lggiv)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="650.5449">User</text><ellipse cx="26.5" cy="663.498" fill="#FEFECE" filter="url(#f4lggiv)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,671.498 L26.5,698.498 M13.5,679.498 L39.5,679.498 M26.5,698.498 L13.5,713.498 M26.5,698.498 L39.5,713.498 " fill="#FEFECE" filter="url(#f4lggiv)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#f4lggiv)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="284" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="291" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#f4lggiv)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="284" y="637.0098"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="291" y="657.5449">Front End</text><rect fill="#FEFECE" filter="url(#f4lggiv)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="748.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="755.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#f4lggiv)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="748.5" y="637.0098"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="755.5" y="657.5449">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="502.2109" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="321.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="250.041"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="382.5938"></rect><rect fill="#FFFFFF" filter="url(#f4lggiv)" height="44.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="791.5" y="545.8359"></rect><polygon fill="#A80036" points="309.5,113.4883,319.5,117.4883,309.5,121.4883,313.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="315.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="107" x="33.5" y="113.0566">Search prospects</text><polygon fill="#A80036" points="779.5,142.7988,789.5,146.7988,779.5,150.7988,783.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="331.5" x2="785.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="395" x="338.5" y="142.3672">GET /prospects?filter=prospectName*startsWith*Albert%20Tan</text><polygon fill="#A80036" points="342.5,187.1094,332.5,191.1094,342.5,195.1094,338.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="336.5" x2="795.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="118" x="348.5" y="171.6777">HTTP 200 {ok:true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="436" x="348.5" y="186.9883">value: [{prospectId:10001, prospectName: "Albert Tan",version:1, ...}]}</text><polygon fill="#A80036" points="309.5,216.7305,319.5,220.7305,309.5,224.7305,313.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="315.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="210" x="33.5" y="216.2988">Select prospect 10001 for editing</text><polygon fill="#A80036" points="779.5,246.041,789.5,250.041,779.5,254.041,783.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="331.5" x2="785.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="144" x="338.5" y="245.6094">GET /prospects/10001</text><polygon fill="#A80036" points="342.5,290.3516,332.5,294.3516,342.5,298.3516,338.5,294.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="336.5" x2="795.5" y1="294.3516" y2="294.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="118" x="348.5" y="274.9199">HTTP 200 {ok:true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="424" x="348.5" y="290.2305">value: {prospectId:10001, prospectName: "Albert Tan",version:1,...}}</text><polygon fill="#A80036" points="37.5,319.9727,27.5,323.9727,37.5,327.9727,33.5,323.9727" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="320.5" y1="323.9727" y2="323.9727"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="250" x="43.5" y="319.541">Display contact UI (Basic) for Albert Tan</text><polygon fill="#A80036" points="309.5,349.2832,319.5,353.2832,309.5,357.2832,313.5,353.2832" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="315.5" y1="353.2832" y2="353.2832"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="212" x="33.5" y="348.8516">Enter birthDate. Tap calculate age</text><polygon fill="#A80036" points="779.5,378.5938,789.5,382.5938,779.5,386.5938,783.5,382.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="331.5" x2="785.5" y1="382.5938" y2="382.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="394" x="338.5" y="378.1621">GET /prospects/age?ageMethod=ANB&amp;birthDate=1980-05-12</text><polygon fill="#A80036" points="342.5,407.9043,332.5,411.9043,342.5,415.9043,338.5,411.9043" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="336.5" x2="795.5" y1="411.9043" y2="411.9043"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="187" x="348.5" y="407.4727">HTTP 200 {ok:true, value: 27 }</text><polygon fill="#A80036" points="37.5,437.2148,27.5,441.2148,37.5,445.2148,33.5,441.2148" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="320.5" y1="441.2148" y2="441.2148"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="111" x="43.5" y="436.7832">Display age as 27</text><polygon fill="#A80036" points="309.5,466.5254,319.5,470.5254,309.5,474.5254,313.5,470.5254" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="315.5" y1="470.5254" y2="470.5254"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="271" x="33.5" y="466.0938">Enter smoker status, occupation. Tap Save.</text><polygon fill="#A80036" points="779.5,541.8359,789.5,545.8359,779.5,549.8359,783.5,545.8359" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="331.5" x2="785.5" y1="545.8359" y2="545.8359"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="144" x="338.5" y="495.4043">PUT /prospects/10001</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="178" x="338.5" y="510.7148">{prospectName: 'Albert Tan',</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="295" x="338.5" y="526.0254">gender: 'Male', mobileNumber: '+8678928292',</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="344" x="338.5" y="541.3359">smoker: "Non-Smoker", occupation:"200" , version: 1 }</text><polygon fill="#A80036" points="342.5,586.0781,332.5,590.0781,342.5,594.0781,338.5,590.0781" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="336.5" x2="795.5" y1="590.0781" y2="590.0781"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="122" x="348.5" y="570.6465">HTTP 200{ ok: true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="420" x="348.5" y="585.957">value: {prospectId:10001, prospectName:'Albert Tan',version:2,....}}</text><polygon fill="#A80036" points="37.5,615.6992,27.5,619.6992,37.5,623.6992,33.5,619.6992" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="325.5" y1="619.6992" y2="619.6992"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="186" x="43.5" y="615.2676">Prospect created successfully</text></g></svg></div>
<p>If Albert had been interested in a proposal, he would have needed to provide additional information, e.g. his nationality, religion, residential addresses, marital status, employment status etc, i.e. his personal data. The sequence diagram to show how the information is stored is still the same as the one above, i.e. we retrieve the record, enter the new information and tap on save.</p>
<h5 id="323-deletion-of-prospect-document">3.2.3 Deletion of prospect document</h5>
<p>An alternate outcome could be that Albert is totally not interested in buying any insurance, and thus the intermediary decides to remove the prospect record in the system. The will be some controls for the removal of prospect data, e.g. if there exists quotations for the prospect, the deletion would not be allowed. In this case, there is no activity for Albert and his prospect record can be deleted.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="631px" preserveaspectratio="none" style="width:836px;height:631px;" version="1.1" viewbox="0 0 836 631" width="836px" zoomandpan="magnify"><defs><filter height="300%" id="fubbr4m" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="411.6582" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="308.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="279.3516"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="470.5254"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="547.457"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="313" x2="313" y1="86.4883" y2="547.457"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="783.5" x2="783.5" y1="86.4883" y2="547.457"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#fubbr4m)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#fubbr4m)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="559.9922">User</text><ellipse cx="26.5" cy="572.9453" fill="#FEFECE" filter="url(#fubbr4m)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,580.9453 L26.5,607.9453 M13.5,588.9453 L39.5,588.9453 M26.5,607.9453 L13.5,622.9453 M26.5,607.9453 L39.5,622.9453 " fill="#FEFECE" filter="url(#fubbr4m)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#fubbr4m)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="271" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="278" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#fubbr4m)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="271" y="546.457"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="278" y="566.9922">Front End</text><rect fill="#FEFECE" filter="url(#fubbr4m)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="735.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="742.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fubbr4m)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="735.5" y="546.457"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="742.5" y="566.9922">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="411.6582" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="308.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="279.3516"></rect><rect fill="#FFFFFF" filter="url(#fubbr4m)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="470.5254"></rect><polygon fill="#A80036" points="296.5,113.4883,306.5,117.4883,296.5,121.4883,300.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="107" x="33.5" y="113.0566">Search prospects</text><polygon fill="#A80036" points="766.5,142.7988,776.5,146.7988,766.5,150.7988,770.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="318.5" x2="772.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="395" x="325.5" y="142.3672">GET /prospects?filter=prospectName*startsWith*Albert%20Tan</text><polygon fill="#A80036" points="329.5,187.1094,319.5,191.1094,329.5,195.1094,325.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="323.5" x2="782.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="118" x="335.5" y="171.6777">HTTP 200 {ok:true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="436" x="335.5" y="186.9883">value: [{prospectId:10001, prospectName: "Albert Tan",version:1, ...}]}</text><polygon fill="#A80036" points="37.5,216.7305,27.5,220.7305,37.5,224.7305,33.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="154" x="43.5" y="216.2988">Display list of prospects</text><polygon fill="#A80036" points="296.5,246.041,306.5,250.041,296.5,254.041,300.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="210" x="33.5" y="245.6094">Select prospect 10001 for editing</text><polygon fill="#A80036" points="766.5,275.3516,776.5,279.3516,766.5,283.3516,770.5,279.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="318.5" x2="772.5" y1="279.3516" y2="279.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="144" x="325.5" y="274.9199">GET /prospects/10001</text><polygon fill="#A80036" points="329.5,319.6621,319.5,323.6621,329.5,327.6621,325.5,323.6621" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="323.5" x2="782.5" y1="323.6621" y2="323.6621"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="118" x="335.5" y="304.2305">HTTP 200 {ok:true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="424" x="335.5" y="319.541">value:{prospectId:10001, prospectName: "Albert Tan", version:1,...}}</text><polygon fill="#A80036" points="37.5,349.2832,27.5,353.2832,37.5,357.2832,33.5,353.2832" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="353.2832" y2="353.2832"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="243" x="43.5" y="348.8516">Display prospect details for Albert Tan</text><polygon fill="#A80036" points="296.5,378.5938,306.5,382.5938,296.5,386.5938,300.5,382.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="382.5938" y2="382.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="116" x="33.5" y="378.1621">Tap on delete icon</text><polygon fill="#A80036" points="37.5,407.9043,27.5,411.9043,37.5,415.9043,33.5,411.9043" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="411.9043" y2="411.9043"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="159" x="43.5" y="407.4727">"Please confirm Deletion"</text><polygon fill="#A80036" points="296.5,437.2148,306.5,441.2148,296.5,445.2148,300.5,441.2148" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="441.2148" y2="441.2148"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="32" x="33.5" y="436.7832">"Yes"</text><polygon fill="#A80036" points="766.5,466.5254,776.5,470.5254,766.5,474.5254,770.5,470.5254" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="318.5" x2="772.5" y1="470.5254" y2="470.5254"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="235" x="325.5" y="466.0938">DELETE /prospects/10001?version=1</text><polygon fill="#A80036" points="329.5,495.8359,319.5,499.8359,329.5,503.8359,325.5,499.8359" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="323.5" x2="782.5" y1="499.8359" y2="499.8359"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="333" x="335.5" y="495.4043">HTTP 200 {ok:true, value: "Prospect record deleted"  }</text><polygon fill="#A80036" points="37.5,525.1465,27.5,529.1465,37.5,533.1465,33.5,529.1465" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="312.5" y1="529.1465" y2="529.1465"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="258" x="43.5" y="524.7148">Prospect record was successfully deleted</text></g></svg></div>
<p>In the use cases described above, the conversation between the front-end application and the eBao Cloud service is as follows :</p>
<ul>
<li><p>fetch a list of prospect records</p></li>
<li><p>select one prospect record to fetch full information</p></li>
<li><p>save changes / delete the selected prospect record</p></li>
</ul>
<p>If it is considered that there is a need to reduce the &quot;chattiness&quot; of the conversation with the eBao Cloud services, an alternate implementation could be as follows:</p>
<ul>
<li><p>fetch a list of detailed prospect records (but limit to only 10 rows)</p></li>
<li><p>save changes / delete the selected prospect record</p></li>
</ul>
<p>The idea is to fetch full information about each prospect up-front instead of just the selected prospect. However, we limit the number of rows to reduce the payload size.</p>
<p>In such a case, the sequence diagram for the deletion of the Albert Tan prospect record would be as follows:</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="588px" preserveaspectratio="none" style="width:836px;height:588px;" version="1.1" viewbox="0 0 836 588" width="836px" zoomandpan="magnify"><defs><filter height="300%" id="f3ojn2q" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="368.3477" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="308.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="161.7988"></rect><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="427.2148"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="504.1465"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="313" x2="313" y1="86.4883" y2="504.1465"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="783.5" x2="783.5" y1="86.4883" y2="504.1465"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#f3ojn2q)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#f3ojn2q)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="516.6816">User</text><ellipse cx="26.5" cy="529.6348" fill="#FEFECE" filter="url(#f3ojn2q)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,537.6348 L26.5,564.6348 M13.5,545.6348 L39.5,545.6348 M26.5,564.6348 L13.5,579.6348 M26.5,564.6348 L39.5,579.6348 " fill="#FEFECE" filter="url(#f3ojn2q)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#f3ojn2q)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="271" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="278" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#f3ojn2q)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="271" y="503.1465"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="278" y="523.6816">Front End</text><rect fill="#FEFECE" filter="url(#f3ojn2q)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="735.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="742.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#f3ojn2q)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="735.5" y="503.1465"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="742.5" y="523.6816">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="368.3477" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="308.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="44.6211" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="161.7988"></rect><rect fill="#FFFFFF" filter="url(#f3ojn2q)" height="29.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="778.5" y="427.2148"></rect><polygon fill="#A80036" points="296.5,113.4883,306.5,117.4883,296.5,121.4883,300.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="186" x="33.5" y="113.0566">Search prospects "Albert Tan"</text><polygon fill="#A80036" points="766.5,157.7988,776.5,161.7988,766.5,165.7988,770.5,161.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="318.5" x2="772.5" y1="161.7988" y2="161.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="162" x="325.5" y="142.3672">POST /prospects/detailed</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="426" x="325.5" y="157.6777">?filter=prospectName*startsWith*Albert%20Tan&amp;offset=0&amp;limit=10</text><polygon fill="#A80036" points="329.5,202.4199,319.5,206.4199,329.5,210.4199,325.5,206.4199" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="323.5" x2="782.5" y1="206.4199" y2="206.4199"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="118" x="335.5" y="186.9883">HTTP 200 {ok:true,</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="436" x="335.5" y="202.2988">value: [{prospectId:10001, prospectName: "Albert Tan",version:1, ...}]}</text><polygon fill="#A80036" points="37.5,232.041,27.5,236.041,37.5,240.041,33.5,236.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="236.041" y2="236.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="240" x="43.5" y="231.6094">Display list of prospects ( rows 1-10 )</text><polygon fill="#A80036" points="296.5,261.3516,306.5,265.3516,296.5,269.3516,300.5,265.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="265.3516" y2="265.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="210" x="33.5" y="260.9199">Select prospect 10001 for editing</text><polygon fill="#A80036" points="37.5,305.6621,27.5,309.6621,37.5,313.6621,33.5,309.6621" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="309.6621" y2="309.6621"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="243" x="43.5" y="290.2305">Display prospect details for Albert Tan</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="210" x="43.5" y="305.541">(use information retrieved earlier)</text><polygon fill="#A80036" points="296.5,335.2832,306.5,339.2832,296.5,343.2832,300.5,339.2832" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="339.2832" y2="339.2832"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="116" x="33.5" y="334.8516">Tap on delete icon</text><polygon fill="#A80036" points="37.5,364.5938,27.5,368.5938,37.5,372.5938,33.5,368.5938" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="307.5" y1="368.5938" y2="368.5938"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="159" x="43.5" y="364.1621">"Please confirm Deletion"</text><polygon fill="#A80036" points="296.5,393.9043,306.5,397.9043,296.5,401.9043,300.5,397.9043" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="302.5" y1="397.9043" y2="397.9043"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="32" x="33.5" y="393.4727">"Yes"</text><polygon fill="#A80036" points="766.5,423.2148,776.5,427.2148,766.5,431.2148,770.5,427.2148" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="318.5" x2="772.5" y1="427.2148" y2="427.2148"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="235" x="325.5" y="422.7832">DELETE /prospects/10001?version=1</text><polygon fill="#A80036" points="329.5,452.5254,319.5,456.5254,329.5,460.5254,325.5,456.5254" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="323.5" x2="782.5" y1="456.5254" y2="456.5254"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="333" x="335.5" y="452.0938">HTTP 200 {ok:true, value: "Prospect record deleted"  }</text><polygon fill="#A80036" points="37.5,481.8359,27.5,485.8359,37.5,489.8359,33.5,485.8359" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="312.5" y1="485.8359" y2="485.8359"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="258" x="43.5" y="481.4043">Prospect record was successfully deleted</text></g></svg></div>
<h5 id="324-bulk-creation-of-prospects">3.2.4 Bulk creation of prospects</h5>
<p>Thus far, we have been looking at creating and maintenance of the prospect record individually, i.e. one at a time. As discussed earlier, there may be cases where the prospect data is assigned by the insurer and for the purpose of efficiency and performance, it may be better to allow for the bulk creation of the prospect record.</p>
<p>In such a scenario, we start from the insurer's perspective, i.e. they have a list of prospect records which they have assigned to their agents. For the purpose of this discussion, we will assume that the insurer has an application that can communicate with the eBao Cloud service.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="232px" preserveaspectratio="none" style="width:785px;height:232px;" version="1.1" viewbox="0 0 785 232" width="785px" zoomandpan="magnify"><defs><filter height="300%" id="fqyebog" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fqyebog)" height="59.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="52.5" y="115.4883"></rect><rect fill="#FFFFFF" filter="url(#fqyebog)" height="59.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="727.5" y="115.4883"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="57" x2="57" y1="38.4883" y2="193.6621"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="732.5" x2="732.5" y1="38.4883" y2="193.6621"></line><rect fill="#FEFECE" filter="url(#fqyebog)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="95" x="8" y="3"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="81" x="15" y="23.5352">Insurer App</text><rect fill="#FEFECE" filter="url(#fqyebog)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="95" x="8" y="192.6621"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="81" x="15" y="213.1973">Insurer App</text><rect fill="#FEFECE" filter="url(#fqyebog)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="684.5" y="3"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="691.5" y="23.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fqyebog)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="684.5" y="192.6621"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="691.5" y="213.1973">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fqyebog)" height="59.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="52.5" y="115.4883"></rect><rect fill="#FFFFFF" filter="url(#fqyebog)" height="59.2422" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="727.5" y="115.4883"></rect><polygon fill="#A80036" points="715.5,111.4883,725.5,115.4883,715.5,119.4883,719.5,115.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="62.5" x2="721.5" y1="115.4883" y2="115.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="165" x="69.5" y="65.0566">POST /assignments/_bulk</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="649" x="69.5" y="80.3672">[ {operation:'CREATE', doc:{assignmentType:"Prospect", prospectName: "Lin Dan", agent: "agent007",..}},</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="643" x="77.5" y="95.6777">{operation:'CREATE', doc:{assignmentType:"Prospect", prospectName: "Lu Kai", agent: "agent007", ..}}...</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="4" x="69.5" y="110.9883">]</text><polygon fill="#A80036" points="68.5,170.7305,58.5,174.7305,68.5,178.7305,64.5,174.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="62.5" x2="731.5" y1="174.7305" y2="174.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="169" x="74.5" y="140.2988">HTTP 200 {ok: true, value=</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="552" x="74.5" y="155.6094">[ {pk: 2000, assignmentType:"Prospect", prospectName: "Lin Dan", agent:"agent007",...},</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="546" x="82.5" y="170.9199">{pk: 2001, assignmentType:"Prospect", prospectName: "Lu Kai", agent:"agent007",...}...]</text></g></svg></div>
<p>Now the assignments are stored on the platform. Say, the front-end application has a dashboard that is displayed upon login and it includes information about the assignment of prospects to the user. In such a case, the user (agent007), can choose to preview the assignments before accepting the assignments.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="605px" preserveaspectratio="none" style="width:1139px;height:605px;" version="1.1" viewbox="0 0 1139 605" width="1139px" zoomandpan="magnify"><defs><filter height="300%" id="fk6ophh" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="385.2793" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="244.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="993.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="132.4844" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="993.5" y="340.3516"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="26" x2="26" y1="86.4883" y2="521.0781"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="249" x2="249" y1="86.4883" y2="521.0781"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="998.5" x2="998.5" y1="86.4883" y2="521.0781"></line><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="83.5352">User</text><ellipse cx="26.5" cy="13" fill="#FEFECE" filter="url(#fk6ophh)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,21 L26.5,48 M13.5,29 L39.5,29 M26.5,48 L13.5,63 M26.5,48 L39.5,63 " fill="#FEFECE" filter="url(#fk6ophh)" style="stroke: #A80036; stroke-width: 2.0;"></path><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="31" x="8" y="533.6133">User</text><ellipse cx="26.5" cy="546.5664" fill="#FEFECE" filter="url(#fk6ophh)" rx="8" ry="8" style="stroke: #A80036; stroke-width: 2.0;"></ellipse><path d="M26.5,554.5664 L26.5,581.5664 M13.5,562.5664 L39.5,562.5664 M26.5,581.5664 L13.5,596.5664 M26.5,581.5664 L39.5,596.5664 " fill="#FEFECE" filter="url(#fk6ophh)" style="stroke: #A80036; stroke-width: 2.0;"></path><rect fill="#FEFECE" filter="url(#fk6ophh)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="207" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="214" y="71.5352">Front End</text><rect fill="#FEFECE" filter="url(#fk6ophh)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="81" x="207" y="520.0781"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="67" x="214" y="540.6133">Front End</text><rect fill="#FEFECE" filter="url(#fk6ophh)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="950.5" y="51"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="957.5" y="71.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fk6ophh)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="950.5" y="520.0781"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="957.5" y="540.6133">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="385.2793" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="244.5" y="117.4883"></rect><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="993.5" y="146.7988"></rect><rect fill="#FFFFFF" filter="url(#fk6ophh)" height="132.4844" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="993.5" y="340.3516"></rect><polygon fill="#A80036" points="232.5,113.4883,242.5,117.4883,232.5,121.4883,236.5,117.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="238.5" y1="117.4883" y2="117.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="131" x="33.5" y="113.0566">Preview assignments</text><polygon fill="#A80036" points="981.5,142.7988,991.5,146.7988,981.5,150.7988,985.5,146.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="254.5" x2="987.5" y1="146.7988" y2="146.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="344" x="261.5" y="142.3672">GET /assignments?filter=assignmentType*eq*Prospect</text><polygon fill="#A80036" points="265.5,187.1094,255.5,191.1094,265.5,195.1094,261.5,191.1094" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="259.5" x2="997.5" y1="191.1094" y2="191.1094"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="715" x="271.5" y="171.6777">HTTP 200 {ok:true, value: [ {pk: 2000, assignmentType:"Prospect", prospectName: "Lin Dan", agent:"agent007",...},</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="550" x="279.5" y="186.9883">{pk: 2001, assignmentType:"Prospect", prospectName: "Lu Kai", agent:"agent007",...}...]}</text><polygon fill="#A80036" points="37.5,216.7305,27.5,220.7305,37.5,224.7305,33.5,220.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="243.5" y1="220.7305" y2="220.7305"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="172" x="43.5" y="216.2988">Display list of assignments</text><polygon fill="#A80036" points="232.5,246.041,242.5,250.041,232.5,254.041,236.5,250.041" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="26.5" x2="238.5" y1="250.041" y2="250.041"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="194" x="33.5" y="245.6094">Select Lin Dan , Lu Kai. Accept.</text><polygon fill="#A80036" points="981.5,336.3516,991.5,340.3516,981.5,344.3516,985.5,340.3516" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="254.5" x2="987.5" y1="340.3516" y2="340.3516"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="147" x="261.5" y="274.9199">POST /prospects/_bulk</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="161" x="261.5" y="290.2305">[{operation:'CREATE', doc:</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="563" x="261.5" y="305.541">{assignmentId:2000,prospectName: "Lin Dan", mobileNumber: 12837122, gender:Male,..}}</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="157" x="265.5" y="320.8516">{operation:'CREATE', doc:</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="593" x="261.5" y="336.1621">{assignmentId:2001, prospectName: "Lu Kai", mobileNumber: "12839943", gender: "Male",..}}..]</text><line style="stroke: #A80036; stroke-width: 1.0;" x1="1003.5" x2="1045.5" y1="400.8359" y2="400.8359"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="1045.5" x2="1045.5" y1="400.8359" y2="413.8359"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="1004.5" x2="1045.5" y1="413.8359" y2="413.8359"></line><polygon fill="#A80036" points="1014.5,409.8359,1004.5,413.8359,1014.5,417.8359,1010.5,413.8359" style="stroke: #A80036; stroke-width: 1.0;"></polygon><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="128" x="1010.5" y="365.4727">Update assignments</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="68" x="1010.5" y="380.7832">(accepted).</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="106" x="1010.5" y="396.0938">Create prospects</text><polygon fill="#A80036" points="265.5,468.8359,255.5,472.8359,265.5,476.8359,261.5,472.8359" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="259.5" x2="997.5" y1="472.8359" y2="472.8359"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="169" x="271.5" y="438.4043">HTTP 200 {ok: true, value=</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="373" x="271.5" y="453.7148">[ {pk: 3000, prospectName: "Lin Dan", agent:"agent007",...},</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="367" x="279.5" y="469.0254">{pk: 3001, prospectName: "Lu Kai", agent:"agent007",...}...]</text><polygon fill="#A80036" points="37.5,498.7676,27.5,502.7676,37.5,506.7676,33.5,502.7676" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="31.5" x2="248.5" y1="502.7676" y2="502.7676"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="143" x="43.5" y="498.3359">New prospects created</text></g></svg></div>
<p>To complete the loop, there may be cases of assignments which are not accepted by the intermediary. In such cases, after the expiry date of the assignments, the insurer may wish to retrieve the assignments that were &quot;not taken up&quot; (expired) and re-assign them.</p>
<div class="plantuml mpe-graph"><!--?xml version="1.0" encoding="UTF-8" standalone="no"?--><svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" contentscripttype="application/ecmascript" contentstyletype="text/css" height="213px" preserveaspectratio="none" style="width:730px;height:213px;" version="1.1" viewbox="0 0 730 213" width="730px" zoomandpan="magnify"><defs><filter height="300%" id="fabvome" width="300%" x="-1" y="-1"><fegaussianblur result="blurOut" stddeviation="2.0"></fegaussianblur><fecolormatrix in="blurOut" result="blurOut2" type="matrix" values="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 .4 0"></fecolormatrix><feoffset dx="4.0" dy="4.0" in="blurOut2" result="blurOut3"></feoffset><feblend in="SourceGraphic" in2="blurOut3" mode="normal"></feblend></filter></defs><g><rect fill="#FFFFFF" filter="url(#fabvome)" height="79.9316" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="52.5" y="69.4883"></rect><rect fill="#FFFFFF" filter="url(#fabvome)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="672.5" y="69.4883"></rect><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="57" x2="57" y1="38.4883" y2="174.7305"></line><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 5.0,5.0;" x1="677.5" x2="677.5" y1="38.4883" y2="174.7305"></line><rect fill="#FEFECE" filter="url(#fabvome)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="95" x="8" y="3"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="81" x="15" y="23.5352">Insurer App</text><rect fill="#FEFECE" filter="url(#fabvome)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="95" x="8" y="173.7305"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="81" x="15" y="194.2656">Insurer App</text><rect fill="#FEFECE" filter="url(#fabvome)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="629.5" y="3"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="636.5" y="23.5352">eBao Cloud</text><rect fill="#FEFECE" filter="url(#fabvome)" height="30.4883" style="stroke: #A80036; stroke-width: 1.5;" width="92" x="629.5" y="173.7305"></rect><text fill="#000000" font-family="sans-serif" font-size="14" lengthadjust="spacingAndGlyphs" textlength="78" x="636.5" y="194.2656">eBao Cloud</text><rect fill="#FFFFFF" filter="url(#fabvome)" height="79.9316" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="52.5" y="69.4883"></rect><rect fill="#FFFFFF" filter="url(#fabvome)" height="44.3105" style="stroke: #A80036; stroke-width: 1.0;" width="10" x="672.5" y="69.4883"></rect><polygon fill="#A80036" points="660.5,65.4883,670.5,69.4883,660.5,73.4883,664.5,69.4883" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0;" x1="62.5" x2="666.5" y1="69.4883" y2="69.4883"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="277" x="69.5" y="65.0566">GET /assignments?filter=status*eq*EXPIRED</text><polygon fill="#A80036" points="73.5,109.7988,63.5,113.7988,73.5,117.7988,69.5,113.7988" style="stroke: #A80036; stroke-width: 1.0;"></polygon><line style="stroke: #A80036; stroke-width: 1.0; stroke-dasharray: 2.0,2.0;" x1="67.5" x2="676.5" y1="113.7988" y2="113.7988"></line><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="169" x="79.5" y="94.3672">HTTP 200 {ok: true, value=</text><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="586" x="79.5" y="109.6777">[{pk: 2000, assignmentType:"Prospect", prospectName: "Rudy Hartono", agent:"agent009",...}]</text><line style="stroke: #A80036; stroke-width: 1.0;" x1="62.5" x2="104.5" y1="148.7305" y2="148.7305"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="104.5" x2="104.5" y1="148.7305" y2="161.7305"></line><line style="stroke: #A80036; stroke-width: 1.0;" x1="57.5" x2="104.5" y1="161.7305" y2="161.7305"></line><polygon fill="#A80036" points="67.5,157.7305,57.5,161.7305,67.5,165.7305,63.5,161.7305" style="stroke: #A80036; stroke-width: 1.0;"></polygon><text fill="#000000" font-family="sans-serif" font-size="13" lengthadjust="spacingAndGlyphs" textlength="277" x="69.5" y="143.9883">Store the list of expired assignments locally</text></g></svg></div>


  </body>
  
</html>