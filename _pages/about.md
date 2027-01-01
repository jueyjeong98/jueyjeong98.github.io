---
layout: about
title: about
permalink: /
subtitle: PhD Fellow, Department of Accounting, Copenhagen Business School

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Solbjerg Plads 3</p>
    <p>2000 Frederiksberg, Denmark</p>
    <p><a href="mailto:jj.ccg@cbs.dk">jj.ccg@cbs.dk</a></p>

selected_papers: false
social: true

announcements:
  enabled: false
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
---

Hi! I am Juyeong (Juey) Jeong, a PhD Fellow at the Center for Corporate Governance, Department of Accounting, Copenhagen Business School. I am also affiliated with the Center for Enterprise Foundations. My research interests are corporate governance, finance and labor, and applied microeconometrics.

## News

<div style="overflow: hidden">
<div class="news">
<table class="table table-sm table-borderless">
{% assign news = site.news | reverse %}
{% for item in news limit: 5 %}
<tr>
<th scope="row" style="width: 20%">{{ item.date | date: '%b %Y' }}</th>
<td>{{ item.content | remove: '<p>' | remove: '</p>' | strip }}</td>
</tr>
{% endfor %}
</table>
</div>
</div>

<div style="clear: both"></div>

## Publications

<style>.publications .abbr { display: none; }</style>

<div class="publications">
{% bibliography --group_by none %}
</div>

## Work in progress

- *Breaching Implicit Insurance: The Cost of Non-Family CEO Succession for Workers* (with Aleksandra Gregorič)
<!-- - *Information Frictions between Firms and Employees: Effects of a Financial Accounting Mandate on Employees' Wages* (with Martin Zafiryadis) -->

<!-- ## Short CV

[Download full CV (PDF)](/assets/pdf/Juyeong_Jeong_CV.pdf) -->

### Education

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <tr>
    <th scope="row" style="width: 22%">2026–present</th>
    <td>PhD Fellow, Copenhagen Business School (expected 2029)</td>
  </tr>
  <tr>
    <th scope="row" style="width: 22%">2024</th>
    <td>MSc in Economics, University of Copenhagen</td>
  </tr>
  <tr>
    <th scope="row" style="width: 22%">2020</th>
    <td>BSc in Economics and Finance, Charles University, Prague<br>Erasmus exchange, University of Barcelona</td>
  </tr>
</table>
</div>

### Research experience

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <tr>
    <th scope="row" style="width: 22%">2024–2026</th>
    <td>Research Assistant to Steen Thomsen, Copenhagen Business School</td>
  </tr>
  <tr>
    <th scope="row" style="width: 22%">2023–2024</th>
    <td>Research Assistant to Niels Westergård-Nielsen, Copenhagen Business School</td>
  </tr>
</table>
</div>

### Teaching

<div class="table-responsive">
<table class="table table-sm table-borderless">
  <tr>
    <th scope="row" style="width: 22%">Summer 2026</th>
    <td>Teaching Assistant, Introduction to Business Statistics, Copenhagen Business School</td>
  </tr>
  <tr>
    <th scope="row" style="width: 22%">Spring 2023, 2024</th>
    <td>Teaching Assistant, International Economics, University of Copenhagen</td>
  </tr>
</table>
</div>
