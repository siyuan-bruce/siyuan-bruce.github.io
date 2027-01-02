---
layout: article
titles:
  # @start locale config
  en      : &EN       Homepage
  en-GB   : *EN
  en-US   : *EN
  en-CA   : *EN
  en-AU   : *EN
  zh-Hans : &ZH_HANS  主页
  zh      : *ZH_HANS
  zh-CN   : *ZH_HANS
  zh-SG   : *ZH_HANS
  fr      : &FR       Accueil
  fr-BE   : *FR
  fr-CA   : *FR
  fr-CH   : *FR
  fr-FR   : *FR
  fr-LU   : *FR
  # @end locale config
key: page-homepage
permalink: /
article_header: false
seo_title: "Bruce (Siyuan) Jin (金思远) | Information Systems PhD, HKUST & Wharton"
description: "Information Systems PhD candidate at HKUST Business School and visiting scholar at Wharton, studying generative AI, the IT workforce, and blockchain governance."
---

<head>
<!-- 2026-12-04 (Bruce): the hero name in a large serif with true small capitals, learned from xinlanemilyhu.com; homepage only -->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+SC:wght@600&display=swap" rel="stylesheet">
<style>
  /* Base styles */
  body {
    line-height: 1.6;
    background-color: #ffffff;
    color: #222;
    margin: 0;
    padding: 0;
  }

  .profile-text {
    margin: 10px;
    text-align: justify;
    text-justify: inter-word;
  }

  ul {
    list-style-type: none;
    padding-left: 0;
  }

  .paper-item {
    margin-bottom: 25px;
    padding-left: 15px;
    border-left: 3px solid #1e3a6e;
  }

  .paper-title {
    font-size: 22px;
    font-weight: 700;
    margin-bottom: 10px;
    color: #111;
    line-height: 1.4;
  }

  .paper-authors {
    font-size: 15px;
    font-weight: 400;
    color: #555;
    margin-bottom: 8px;
  }

  .conference-info {
    color: #555;
    font-weight: 600;
    font-size: 14px;
    margin-top: 6px;
  }

  /* CV Section */
  .cv-heading {
    margin: 26px 10px 0;
    font-size: 20px;
    font-weight: 700;
    color: #111;
    letter-spacing: -0.01em;
  }

  .cv-section {
    margin: 8px 10px 10px;
    padding-top: 8px;
    border-top: 1px solid #d8dde6;
    line-height: 1.6;
  }

  .cv-blurb {
    font-size: 14px;
    color: #444;
    margin: 0 0 10px;
  }

  .cv-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 10px;
  }

  .cv-button {
    display: inline-block;
    padding: 7px 16px;
    background-color: #1A5DCB;
    color: #fff !important;
    font-size: 14px;
    font-weight: 600;
    border-radius: 3px;
    text-decoration: none !important;
  }

  .cv-button:hover {
    background-color: #14479c;
  }

  .cv-updated {
    font-size: 12.5px;
    color: #888;
  }

  /* News Section */
  .news-heading,
  .news-section {
    display: none;
  }

  .news-section {
    margin: 10px;
    line-height: 1.5;
  }

  .news-year {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin: 18px 0 4px;
    padding-bottom: 6px;
    border-bottom: 1px solid #d8dde6;
  }

  .news-year:first-child {
    margin-top: 2px;
  }

  .news-year-label {
    font-size: 18px;
    font-weight: 700;
    color: #111;
    letter-spacing: -0.01em;
  }

  .news-year-count {
    font-size: 11.5px;
    color: #999;
    font-weight: 500;
    font-variant-numeric: tabular-nums;
  }

  .news-item {
    display: grid;
    grid-template-columns: 80px 82px 1fr;
    column-gap: 14px;
    align-items: baseline;
    padding: 8px 0;
    border-bottom: 1px solid #f3f3f3;
  }

  .news-item:last-child {
    border-bottom: none;
  }

  .news-date {
    font-size: 13px;
    font-weight: 600;
    color: #666;
    text-align: right;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  .news-cat {
    display: inline-block;
    font-size: 10.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    padding: 2px 8px;
    border-radius: 10px;
    border: 1px solid;
    text-align: center;
    white-space: nowrap;
    line-height: 1.45;
    justify-self: start;
  }

  .news-item.cat-paper .news-cat {
    color: #1e3a6e;
    border-color: #c5d0e0;
    background: #f0f4fb;
  }

  .news-item.cat-award .news-cat {
    color: #8B5C2A;
    border-color: #d8c4ae;
    background: #faf3eb;
  }

  .news-item.cat-talk .news-cat {
    color: #2d6a3e;
    border-color: #b9d4c2;
    background: #eef6f1;
  }

  .news-item.cat-service .news-cat {
    color: #6e2a3e;
    border-color: #d8b6c2;
    background: #fbf0f4;
  }

  .news-item.cat-milestone .news-cat {
    color: #4a4a4a;
    border-color: #d0d0d0;
    background: #f3f3f3;
  }

  .news-content {
    font-size: 14.5px;
    color: #333;
  }

  .news-content strong {
    color: #111;
    font-weight: 600;
  }

  .news-content a {
    text-decoration: none;
    color: #1e3a6e;
  }

  .news-content a:hover {
    text-decoration: underline;
  }

  .news-older {
    margin-top: 14px;
    border: 1px solid #e0e0e0;
    border-radius: 4px;
    background: #fafbfd;
  }

  .news-older > summary {
    padding: 10px 14px;
    font-size: 13.5px;
    font-weight: 600;
    color: #1e3a6e;
    cursor: pointer;
    list-style: none;
    user-select: none;
    transition: background 0.15s;
  }

  .news-older > summary::-webkit-details-marker {
    display: none;
  }

  .news-older > summary::before {
    content: '▸';
    display: inline-block;
    margin-right: 8px;
    color: #888;
    transition: transform 0.18s ease;
  }

  .news-older[open] > summary::before {
    transform: rotate(90deg);
  }

  .news-older > summary:hover {
    background: #f0f4fb;
  }

  .news-older[open] > summary {
    border-bottom: 1px solid #e0e0e0;
  }

  .news-older-inner {
    padding: 4px 14px 10px;
  }

  @media (max-width: 600px) {
    .news-item {
      grid-template-columns: 64px 1fr;
      grid-template-rows: auto auto;
      column-gap: 10px;
      row-gap: 4px;
      padding: 9px 0;
    }

    .news-date {
      grid-column: 1;
      grid-row: 1 / span 2;
      font-size: 12px;
      align-self: center;
    }

    .news-cat {
      grid-column: 2;
      grid-row: 1;
      font-size: 9.5px;
      padding: 1px 7px;
    }

    .news-content {
      grid-column: 2;
      grid-row: 2;
      font-size: 14px;
    }

    .news-year-label {
      font-size: 16px;
    }
  }

  /* Desktop layout */
  @media screen and (min-width: 600px) {
    .card {
      display: flex;
      background-color: #fff;
      border: 1px solid #e0e0e0;
      padding: 16px;
      margin: 8px 0;
      border-radius: 2px;
      position: relative;
      width: 100%;
      max-width: 1000px;
    }

    .card-content {
      max-width: 70%;
    }

    .card h3 {
      font-size: 1.35em;
      margin-bottom: 2px;
      margin-top: 0;
      color: #111;
    }

    .card small {
      font-size: 0.875em;
      color: #666;
      display: block;
      margin-bottom: 8px;
    }

    .card ul {
      list-style-type: none;
      padding: 0;
    }

    .card ul li {
      margin-bottom: 0;
      padding-left: 20px;
    }

    /* Timeline */
    .timeline {
      position: relative;
      margin-left: 20px;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 10px;
      top: 10px;
      bottom: 0;
      width: 1px;
      background-color: #ccc;
    }

    .timeline-item {
      display: flex;
      align-items: center;
      margin-bottom: 16px;
      padding-left: 40px;
      position: relative;
    }

    .university-logo {
      height: 160px;
      justify-self: end;
      align-self: flex-start;
    }

    .timeline-item::before {
      content: '';
      position: absolute;
      left: 7px;
      top: 8px;
      width: 7px;
      height: 7px;
      background-color: #1e3a6e;
      border-radius: 50%;
    }

    header.header {
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
    }
  }

  /* Mobile adjustments */
  @media (max-width: 600px) {
    .card {
      max-width: 100%;
      padding: 14px;
      margin: 8px 0;
    }

    h3 {
      font-size: 1.1em;
    }

    p,
    ul li {
      font-size: 0.95em;
    }

    .timeline-item::before {
      content: '';
      position: absolute;
      left: 7px;
      top: 8px;
      width: 7px;
      height: 7px;
      background-color: #1e3a6e;
      border-radius: 50%;
    }
  }

  /* ---- Upcoming talks ---- */
  .talks-heading {
    margin: 26px 10px 0;
    font-size: 20px;
    font-weight: 700;
    color: #111;
    letter-spacing: -0.01em;
    display: flex;
    align-items: baseline;
    gap: 10px;
  }

  .talks-count {
    font-size: 11.5px;
    font-weight: 500;
    color: #999;
    letter-spacing: 0;
    font-variant-numeric: tabular-nums;
  }

  .talks-grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 10px;
    margin: 12px 10px 6px;
    text-align: left;
  }

  .talk-card {
    display: flex;
    align-items: stretch;
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 4px;
    overflow: hidden;
    transition: transform 0.18s ease, box-shadow 0.18s ease, border-color 0.18s ease;
  }

  .talk-card:hover {
    transform: translateY(-2px);
    box-shadow: 0 4px 14px rgba(30, 58, 110, 0.12);
    border-color: #c5d0e0;
  }

  .talk-date {
    flex: 0 0 62px;
    background: linear-gradient(160deg, #26467f 0%, #1e3a6e 100%);
    color: #fff;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 10px 4px;
    line-height: 1.15;
  }

  .talk-month {
    font-size: 15px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
  }

  .talk-year {
    font-size: 11px;
    font-weight: 500;
    color: #b9c6de;
    font-variant-numeric: tabular-nums;
  }

  .talk-day {
    font-size: 21px;
    font-weight: 700;
    line-height: 1.05;
    font-variant-numeric: tabular-nums;
    margin: 1px 0 0;
  }

  .talk-session {
    font-size: 12px;
    color: #1e3a6e;
    font-weight: 600;
    margin-bottom: 3px;
  }

  .talk-meta {
    font-size: 11.5px;
    color: #8a8a8a;
    font-weight: 500;
  }

  .talk-meta span + span::before {
    content: '\00b7';
    margin: 0 6px;
    color: #c8c8c8;
  }

  .talk-card.kind-invited .talk-kind {
    color: #fff;
    background: #1e3a6e;
    border-color: #1e3a6e;
  }

  .talk-body {
    flex: 1 1 auto;
    padding: 10px 14px 11px;
    min-width: 0;
  }

  .talk-venue-row {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    gap: 8px;
    margin-bottom: 3px;
  }

  .talk-venue {
    font-size: 14px;
    font-weight: 700;
    color: #111;
    letter-spacing: -0.01em;
  }

  .talk-venue a {
    color: inherit;
    text-decoration: none;
    border-bottom: 1px solid #c5d0e0;
  }

  .talk-venue a:hover { border-bottom-color: #1e3a6e; }

  .talk-kind {
    flex: 0 0 auto;
    font-size: 9.5px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    padding: 2px 7px;
    border-radius: 10px;
    border: 1px solid;
    white-space: nowrap;
    line-height: 1.5;
    color: #1e3a6e;
    border-color: #c5d0e0;
    background: #f0f4fb;
  }

  .talk-card.kind-workshop .talk-kind,
  .talk-card.kind-consortium .talk-kind {
    color: #2d6a3e;
    border-color: #b9d4c2;
    background: #eef6f1;
  }

  .talk-card.kind-seminar .talk-kind {
    color: #8B5C2A;
    border-color: #d8c4ae;
    background: #faf3eb;
  }

  .talk-title {
    font-size: 12.5px;
    color: #444;
    line-height: 1.45;
    margin-bottom: 4px;
  }

  .talk-place {
    font-size: 11.5px;
    color: #8a8a8a;
    font-weight: 500;
  }

  @media (max-width: 520px) {
    .talks-grid { grid-template-columns: 1fr; margin: 12px 6px 6px; }
    .talk-date  { flex-basis: 54px; }
  }

  /* 2026-11-21 (Bruce): "the homepage text are too wider". One centered column whose text
     edges line up with the 780px column (800px less the 10px side margins of each block) */
  .article__content { max-width: 800px; margin-left: auto; margin-right: auto; }
  @media (max-width: 600px) {
    .article__content { margin-left: -10px; margin-right: -10px; }
  }

  /* 2026-11-21 (Bruce): "go ahead and apply Calm". Same content and order; one emphasis,
     links in regular weight, space instead of boxes. Delete this block to undo it. */
  .profile-text { text-align: left !important; }
  .profile-text p { margin-bottom: 18px; }
  .profile-text a { font-weight: 400 !important; }
  /* 2026-11-21 (Bruce): homepage section headings in the shared .sec style (site-pages.css): space and a hairline above */
  .article__content .talks-heading, .article__content .cv-heading { display: block; margin: 56px 10px 14px; padding: 36px 0 0 !important; border: 0 !important; border-top: 1px solid #e7e9ed !important; font-size: 20px; font-weight: 600; line-height: 1.35; letter-spacing: -0.01em; color: #1a1a1a; }
  .talks-grid { gap: 0; margin-top: 0; }
  .talk-card, .talk-card:hover { border: 0; border-radius: 0; background: none; transform: none; box-shadow: none; padding: 12px 0; }
  .talk-date { flex: 0 0 128px; padding-right: 14px !important; background: none; color: #8b919a; flex-direction: row; flex-wrap: wrap; align-items: baseline; align-content: flex-start; justify-content: flex-start; gap: 0 4px; padding: 1px 0 0; }
  .talk-month, .talk-day, .talk-year { font-size: 13.5px; font-weight: 400; color: #8b919a; text-transform: none; letter-spacing: 0; margin: 0; line-height: 1.5; }
  .talk-kind { display: none; }
  .talk-body { padding: 0 !important; }
  .talk-venue { font-size: 15.5px; font-weight: 600; }
  .talk-title { font-size: 14.5px; color: #545b66; }
  .talk-meta { font-size: 14px; font-weight: 400; color: #8b919a; margin-top: 2px; }
  .talk-meta a { color: #1e3a6e; font-weight: 400; }
  .cv-section { border-top: 0; margin-top: 0; padding-top: 0; }
  .cv-button { background: none !important; color: #1e3a6e !important; padding: 0 !important; font-weight: 500 !important; }
  @media (max-width: 520px) {
    .talk-date { flex-basis: 96px; }
    .talks-grid { margin-left: 10px; margin-right: 10px; }
  }
  /* 2026-12-04 (Bruce): "maybe the photo should be larger", "deep color", "the photo should go smoothly to change to the
     color of the background", "assume you are top top top designers". One deep navy band. The photo fills the right of the
     band at full height and dissolves into the navy on its left and bottom edges; the name, roles and links sit in the
     780px column, so their left edge lines up with the bio below. Type contrast learned from xinlanemilyhu.com: one large
     name in a serif with true small capitals, a short hairline, the roles in the body serif, the links in small spaced
     capitals. No counter or progress line; a quiet caption sits at the column's right edge. */
  html, body { overflow-x: clip; }
  .home-hero { --hero-bg: #0b1d3a; position: relative; width: 100vw; margin-left: calc(50% - 50vw); background: var(--hero-bg); color: #eef1f5; overflow: hidden; }
  .home-hero a.home-hero-photos { position: absolute; top: 0; right: 0; bottom: 0; width: min(62vw, 1100px); display: block; border: 0 !important; }
  .home-hero-photos img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; opacity: 0; transition: opacity 1.4s ease; filter: saturate(0.9); }
  .home-hero-photos img.on { opacity: 1; }
  .home-hero-photos::after { content: ""; position: absolute; inset: 0; pointer-events: none;
    /* eased stops, so the photo dissolves without a visible edge; a light navy wash calms the bright screens */
    background:
      linear-gradient(90deg, var(--hero-bg) 0%, rgba(11, 29, 58, 0.97) 8%, rgba(11, 29, 58, 0.9) 16%, rgba(11, 29, 58, 0.76) 24%, rgba(11, 29, 58, 0.56) 32%, rgba(11, 29, 58, 0.34) 40%, rgba(11, 29, 58, 0.15) 48%, rgba(11, 29, 58, 0.04) 56%, rgba(11, 29, 58, 0) 62%),
      linear-gradient(0deg, var(--hero-bg) 0%, rgba(11, 29, 58, 0.6) 10%, rgba(11, 29, 58, 0.2) 20%, rgba(11, 29, 58, 0) 30%),
      linear-gradient(180deg, rgba(11, 29, 58, 0.4) 0%, rgba(11, 29, 58, 0) 20%),
      rgba(11, 29, 58, 0.14); }
  .home-hero-inner { position: relative; z-index: 1; display: flex; flex-direction: column; justify-content: center; max-width: 812px; min-height: clamp(440px, 40vw, 580px); margin: 0 auto; padding: 56px 16px; box-sizing: border-box; pointer-events: none; }
  .home-hero-text { max-width: 520px; pointer-events: auto; }
  .article__content .home-hero-name { margin: 0 !important; padding: 0 !important; border: 0 !important; font-family: 'Cormorant SC', 'Roboto Serif', Georgia, serif; font-size: clamp(40px, 5vw, 62px); font-weight: 600; line-height: 1; letter-spacing: 0.02em; color: #fff; }
  .home-hero-cn { display: block; margin: 14px 0 0 2px; font-family: 'Roboto Serif', Georgia, serif; font-size: 16px; font-weight: 400; line-height: 1.3; letter-spacing: 0.4em; color: rgba(238, 241, 245, 0.6); }
  .home-hero-rule { width: 40px; height: 1px; margin: 28px 0 22px; background: rgba(238, 241, 245, 0.38); }
  .home-hero-role { margin: 0; font-size: 15.5px; line-height: 1.7; color: rgba(238, 241, 245, 0.8); }
  /* 2026-12-04 (Bruce): like xinlanemilyhu.com, no Scholar or LinkedIn links in the hero; a row after the bio "duplicated with the bottom ones", so they live only in the footer */
  /* 2026-12-04 (Bruce): "should we add pronounciation of my chinese name", then "go ahead": one small gray note under the bio */
  .article__content .profile-note { margin: 4px 0 0; font-size: 14px; line-height: 1.6; color: #545b66; }
  .home-hero-cap { position: absolute; right: max(16px, calc(50vw - 390px)); bottom: 18px; z-index: 1; margin: 0; font-size: 12px; font-style: italic; letter-spacing: 0.02em; color: rgba(238, 241, 245, 0.62); pointer-events: none; }
  .profile-text { margin-top: 40px; }
  @media (prefers-reduced-motion: reduce) {
    .home-hero-photos img { transition: none; }
  }
  /* Phones: the photo runs the full width at the top of the band and dissolves downward into the navy; the text follows */
  @media (max-width: 600px) {
    .home-hero a.home-hero-photos { position: relative; width: 100%; aspect-ratio: 3 / 2; }
    .home-hero-photos::after { background: linear-gradient(0deg, var(--hero-bg) 0%, rgba(11, 29, 58, 0.75) 12%, rgba(11, 29, 58, 0.3) 28%, rgba(11, 29, 58, 0) 46%), rgba(11, 29, 58, 0.1); }
    .home-hero-inner { min-height: 0; margin-top: -28px; padding: 0 16px 32px; }
    .article__content .home-hero-name { font-size: min(38px, 9.9vw); }
    .home-hero-cn { margin-top: 10px; font-size: 14px; }
    .home-hero-rule { margin: 20px 0 16px; }
    .home-hero-role { font-size: 13.5px; }
    .home-hero-cap { display: none; }
    .profile-text { margin-top: 24px; }
  }
</style>
</head>

<!-- 2026-12-04 (Bruce): one deep navy band. The photo fills the right of the band, fades into the navy and still opens
     the gallery. Desktop photos are large crops (hero-*.webp; the ICIS and Monterey crops put the subject right of centre; Monterey
     added 2026-12-04, Bruce: "add the photo from San Francsico trip", "this one"; opening photo since 2026-12-25, Bruce: "landing page photo, please use the second one"; the Fintechstic mentoring photo the same day, "include this photo as well",
     shown at object-position 50% 8% so wide screens keep his head; the WISE 2026 talk added 2026-12-22, Bruce: "add it to homepage as well", and reframed 2026-12-23, "mine look too big": the portrait photo
     fills only the right 70% of its canvas and fades into the navy, so he is about as large as in the ICIS slide; the phone crop has the same framing, "do the same for phones"); phones use
     the 3:2 "-wide" crops. All in assets/images/home without metadata. -->
<section class="home-hero" aria-label="Profile">
  <a class="home-hero-photos" href="/gallery.html" title="More photos" aria-label="View photo gallery">
    <picture><source media="(max-width: 600px)" srcset="/assets/images/home/monterey-wide.webp" width="960" height="640" /><img class="on" src="/assets/images/home/hero-monterey.webp" width="1400" height="933" alt="Bruce (Siyuan) Jin on the Monterey coast, California" fetchpriority="high" decoding="async" data-cap="Monterey coast, California, 2026" /></picture>
    <picture><source media="(max-width: 600px)" srcset="/assets/images/home/sf-talk-wide.webp" width="960" height="640" /><img src="/assets/images/home/hero-sf.webp" width="1600" height="1066" alt="Bruce (Siyuan) Jin presenting at the Wharton AI Conference in San Francisco" decoding="async" data-cap="Wharton AI Conference, San Francisco, 2026" /></picture>
    <picture><source media="(max-width: 600px)" srcset="/assets/images/home/wise-wide.webp" width="1200" height="800" /><img src="/assets/images/home/hero-wise.webp" width="1600" height="1066" style="object-position: 100% 50%" alt="Bruce (Siyuan) Jin presenting at WISE 2026 in Lisbon" decoding="async" data-cap="WISE, Lisbon, 2026" /></picture>
    <picture><source media="(max-width: 600px)" srcset="/assets/images/home/icis-2024-wide.webp" width="960" height="640" /><img src="/assets/images/home/hero-icis.webp" width="827" height="534" alt="At ICIS 2024 in Bangkok" decoding="async" data-cap="ICIS 2024, Bangkok" /></picture>
    <picture><source media="(max-width: 600px)" srcset="/assets/images/home/mentor-wide.webp" width="960" height="640" /><img src="/assets/images/home/hero-mentor.webp" width="1500" height="1000" style="object-position: 50% 8%" alt="Bruce (Siyuan) Jin mentoring students at the HKUST Fintechstic Competition" decoding="async" data-cap="Mentoring at the HKUST Fintechstic Competition, 2022" /></picture>
  </a>
  <p class="home-hero-cap" aria-hidden="true">Monterey coast, California, 2026</p>
  <div class="home-hero-inner">
    <div class="home-hero-text">
      <h1 class="home-hero-name">Bruce (Siyuan) Jin<span class="home-hero-cn">金思远</span></h1>
      <div class="home-hero-rule" aria-hidden="true"></div>
      <p class="home-hero-role">PhD Candidate in Information Systems, HKUST<br />Visiting Scholar, The Wharton School</p>
    </div>
  </div>
</section>
<script>
  (function () {
    var hero = document.querySelector('.home-hero');
    if (!hero) return;
    var imgs = hero.querySelectorAll('.home-hero-photos img');
    var cap = hero.querySelector('.home-hero-cap');
    var n = imgs.length, k = 0;
    if (n === 1 || window.matchMedia('(prefers-reduced-motion: reduce)').matches) return;
    setInterval(function () {
      k = (k + 1) % n;
      for (var m = 0; m !== n; m++) imgs[m].classList.toggle('on', m === k);
      cap.textContent = imgs[k].getAttribute('data-cap') || '';
    }, 6000);
  })();
</script>

<div class="profile-text">
    <!-- 2026-11-15 (Bruce): "make this part more concise". -->
    {% comment %} 2026-12-31 (Bruce): "no need to mention advisors"; both names left the first sentence. {% endcomment %}
    {% comment %} 2027-01-02 (Bruce): the sentence "He is on the 2026-2027 job market." dropped. {% endcomment %}
    {% comment %} 2026-12-10 (Bruce): "no need to mention `and two papers are in revision at Information Systems Research.` in the homepage". {% endcomment %}
    {% comment %} 2026-12-10 (Bruce): the blockchain clause follows the Research page question ("how blockchain's unique features change user behavior"). {% endcomment %}
    <p>
      <strong>Bruce (Siyuan) Jin (金思远)</strong> is a PhD candidate in Information Systems at HKUST Business School and a visiting scholar at the Wharton School through December 2026.
    </p>
    <p>
      His research asks how blockchain&rsquo;s unique features change user behavior and how generative AI reshapes the organization of expertise inside firms. His work appears in the <em>Journal of Management Information Systems</em> (JMIS, FT50).
    </p>
    <p>
      He has contributed to Hong Kong Monetary Authority white papers on central bank digital currencies and quantum computing, and his <a href="/policy.html">policy work</a> has been covered by more than 70 news outlets. Before HKUST, he spent two years as a blockchain engineer at the <a href="https://www.ventures.hsbc.com/en/about-us">HSBC Laboratory</a>.
    </p>
    <p class="profile-note">Siyuan (思远, Sīyuǎn) is pronounced <em>suh-ywen</em>; he goes by Bruce.</p>
    <!-- 2026-11-21 (Bruce): reviewing and the IS Reading Group left the bio (Service page; Best Reviewer Award under Research > Awards). The policy paragraph is two sentences; outlet names and the 2021 Global CBDC Challenge finals sit on the Policy page. -->
</div>

<!-- 2026-11-21 (Bruce): "no need to show research streams we already introduced in the text". The streams live on the Research page. -->

{% if site.data.talks and site.data.talks.size > 0 %}
<h2 class="talks-heading">Upcoming Talks</h2>
<div class="talks-grid">
  {% for talk in site.data.talks %}
  <div class="talk-card kind-{{ talk.kind | default: 'conference' }}">
    <div class="talk-date">
      <span class="talk-month">{{ talk.month }}</span>
      {% if talk.day %}<span class="talk-day">{{ talk.day }}</span>{% endif %}
      <span class="talk-year">{{ talk.year }}</span>
    </div>
    <div class="talk-body">
      <div class="talk-venue-row">
        <span class="talk-venue">{% if talk.url %}<a href="{{ talk.url }}" target="_blank" rel="noopener noreferrer">{{ talk.venue }}</a>{% else %}{{ talk.venue }}{% endif %}</span>
      </div>
      {% if talk.session %}<div class="talk-session">{{ talk.session }}</div>{% endif %}
      <div class="talk-meta">
        {% if talk.paper %}<span><a href="/research.html#{{ talk.paper }}" title="{{ talk.title }}">{{ talk.short | default: talk.title }}</a></span>{% elsif talk.title %}<span>{{ talk.title }}</span>{% endif %}
        {% if talk.place %}<span>{{ talk.place }}</span>{% endif %}
        {% if talk.speaker %}<span>Presented by {{ talk.speaker }}</span>{% endif %}
        {% if talk.time %}<span>{{ talk.time }}</span>{% endif %}
        {% if talk.room %}<span>{{ talk.room }}</span>{% endif %}
      </div>
    </div>
  </div>
  {% endfor %}
</div>
{% endif %}

<!-- 2026-12-26 (Bruce): News is back with one item, in the style of the talk rows; the older entries below stay hidden. -->
<h2 class="talks-heading">News</h2>
<div class="talks-grid">
  <div class="talk-card kind-conference">
    <div class="talk-date">
      <span class="talk-month">Dec</span>
      <span class="talk-year">2026</span>
    </div>
    <div class="talk-body">
      <div class="talk-venue-row">
        <span class="talk-venue">Inaugural Polymarket Fellow</span>
      </div>
      <div class="talk-meta">
        <span>Polymarket Institute and Carnegie Mellon University</span>
      </div>
    </div>
  </div>
</div>

<!-- 2026-11-24 (Bruce): Curriculum Vitae section dropped; it duplicated the CV link in the top bar. -->

<h2 class="news-heading">News</h2>
<div class="news-section">
  <div class="news-year">
    <span class="news-year-label">2026</span>
    <span class="news-year-count">8 highlights</span>
  </div>

  <div class="news-item cat-paper">
    <div class="news-date">Aug 2026</div>
    <span class="news-cat">Paper</span>
    <div class="news-content">
      Paper on AI adoption and team expansion accepted at <strong>CIST 2026</strong>.
    </div>
  </div>

  <div class="news-item cat-paper">
    <div class="news-date">Aug 2026</div>
    <span class="news-cat">Paper</span>
    <div class="news-content">
      Paper on ambient information and selective entry (mobile widgets) accepted at <strong>CIST 2026</strong>.
    </div>
  </div>

  <div class="news-item cat-talk">
    <div class="news-date">Jul 2026</div>
    <span class="news-cat">Talk</span>
    <div class="news-content">
      Two papers accepted to the <strong>MISQ Virtual Paper Development Workshop</strong>.
    </div>
  </div>

  <div class="news-item cat-paper">
    <div class="news-date">2026</div>
    <span class="news-cat">Paper</span>
    <div class="news-content">
      Papers accepted at <span style="color:#1A5DCB;"><strong><em>Journal of Management Information Systems</em></strong> (JMIS, FT50)</span> and <span style="color:#1A5DCB;"><strong><em>ACM Transactions on Management Information Systems</em></strong> (TMIS)</span>.
    </div>
  </div>

  <div class="news-item cat-talk">
    <div class="news-date">Jun 2026</div>
    <span class="news-cat">Talk</span>
    <div class="news-content">
      Paper on AI adoption and time-zone frictions in global software teams selected for the <strong>HKUST IS Summer Workshop 2026</strong>.
    </div>
  </div>

  <div class="news-item cat-talk">
    <div class="news-date">May 2026</div>
    <span class="news-cat">Talk</span>
    <div class="news-content">
      Papers accepted to the <strong>INFORMS Annual Meeting 2026</strong> and <strong>CNAIS ISR Paper Development Workshop</strong>.
    </div>
  </div>

  <div class="news-item cat-award">
    <div class="news-date">May 2026</div>
    <span class="news-cat">Honor</span>
    <div class="news-content">
      Selected for the <strong>PACIS 2026 Doctoral Consortium</strong>.
    </div>
  </div>

  <div class="news-item cat-talk">
    <div class="news-date">Mar 2026</div>
    <span class="news-cat">Lecture</span>
    <div class="news-content">
      Invited as a guest lecturer on blockchain at <strong>South China University of Technology</strong>.
    </div>
  </div>
  <details class="news-older">
    <summary>Show earlier news (27 updates from 2025 and before)</summary>
    <div class="news-older-inner">
      <div class="news-year">
        <span class="news-year-label">2025</span>
        <span class="news-year-count">13 updates</span>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Dec 2025</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          Received the Best Reviewer Award at <strong>ICIS 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-award">
        <div class="news-date">Dec 2025</div>
        <span class="news-cat">Grant</span>
        <div class="news-content">
          Awarded the <strong>NSFC Young Student Basic Research Program</strong> grant (PhD Student, 2026–2027, 300K RMB).
        </div>
      </div>
      <div class="news-item cat-award">
        <div class="news-date">Dec 2025</div>
        <span class="news-cat">Honor</span>
        <div class="news-content">
          Paper on seniority and AI-augmented code contributions nominated for the <strong>ICIS 2025 Best Short Paper Award</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Oct 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on stablecoin transparency accepted at <strong>CIST 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Jul 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on Copilot's impact accepted at <strong>ICIS 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-talk">
        <div class="news-date">Jun 2025</div>
        <span class="news-cat">Talk</span>
        <div class="news-content">
          Paper on blockchain-based K-Pop community selected for the <strong>HKUST IS Summer Workshop 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Jun 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on consumer perception of rCBDC adoption accepted at
          <strong><a href="https://dl.acm.org/doi/10.1145/3756329">ACM Distributed Ledger Technologies: Research and Practice</a></strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Apr 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on code review accepted at <strong>SCECR 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Apr 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on stablecoin transparency accepted at <strong>SCECR 2025</strong>.
        </div>
      </div>
      <div class="news-item cat-talk">
        <div class="news-date">Apr 2025</div>
        <span class="news-cat">Talk</span>
        <div class="news-content">
          Presented at the <strong>2025 HKUST PhD Student Conference</strong>.
        </div>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Mar 2025</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          Selected as a mentor for the <strong>2025 HKUST Web3 Ideathon Competition</strong>.
        </div>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Mar 2025</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          <strong>IS Reading Group</strong> reached over 100 members.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Feb 2025</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on root cause analysis accepted at <strong>AIOps 2025</strong>.
        </div>
      </div>

      <div class="news-year">
        <span class="news-year-label">2024</span>
        <span class="news-year-count">11 updates</span>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Dec 2025</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          Selected to participate in the <strong>MISQ Reviewer Workshop</strong>.
        </div>
      </div>
      <div class="news-item cat-award">
        <div class="news-date">Dec 2024</div>
        <span class="news-cat">Award</span>
        <div class="news-content">
          Received the <strong>HKUST Young Scientists Program Award (FinTech)</strong>.
        </div>
      </div>
      <div class="news-item cat-award">
        <div class="news-date">Nov 2024</div>
        <span class="news-cat">Honor</span>
        <div class="news-content">
          Paper on blockchain-based K-Pop community nominated for the <strong>ICIS 2024 Best Short Paper Award</strong>.
        </div>
      </div>
      <div class="news-item cat-talk">
        <div class="news-date">Nov 2024</div>
        <span class="news-cat">Talk</span>
        <div class="news-content">
          Presented research on blockchain infrastructure governance at the <strong>2024 Greater Bay Area Finance Workshop</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Aug 2024</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on blockchain-based K-Pop community accepted at <strong>CIST 2024</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Aug 2024</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on code review accepted at <strong>CIST 2024</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Jul 2024</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on blockchain-based K-Pop community accepted at the <strong>ICIS 2024 Fintech Track</strong>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Jul 2024</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on stablecoin transparency accepted at <strong>ICIS 2024</strong>.
        </div>
      </div>
      <div class="news-item cat-milestone">
        <div class="news-date">Jul 2024</div>
        <span class="news-cat">Milestone</span>
        <div class="news-content">
          Successfully passed the <strong>PhD Qualification Exam</strong> and advanced to candidacy.
        </div>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Jun 2024</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          Paper accepted for the <strong>MIS Quarterly Virtual Paper Development Workshop</strong>.
        </div>
      </div>
      <div class="news-item cat-talk">
        <div class="news-date">May 2024</div>
        <span class="news-cat">Talk</span>
        <div class="news-content">
          Presented at the <strong>HKUST PhD Student Conference</strong>.
        </div>
      </div>

      <div class="news-year">
        <span class="news-year-label">2023</span>
        <span class="news-year-count">2 updates</span>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Oct 2023</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Joint policy paper "e-HKD Pilot Programme" published by the <a href="https://www.hkma.gov.hk/media/eng/doc/key-information/press-release/2023/20231030e3a1.pdf"><strong>Hong Kong Monetary Authority</strong></a>.
        </div>
      </div>
      <div class="news-item cat-paper">
        <div class="news-date">Sep 2023</div>
        <span class="news-cat">Paper</span>
        <div class="news-content">
          Paper on software metrics distributions accepted at <strong>QRS 2023</strong>.
        </div>
      </div>

      <div class="news-year">
        <span class="news-year-label">2022</span>
        <span class="news-year-count">1 update</span>
      </div>
      <div class="news-item cat-service">
        <div class="news-date">Dec 2022</div>
        <span class="news-cat">Service</span>
        <div class="news-content">
          Selected as a mentor for the <strong>2022 HKUST Fintechstic Competition</strong>.
        </div>
      </div>
    </div>
  </details>
</div>

<!-- 2026-11-21 (Bruce): "drop the visitor count". -->


<meta name="viewport" content="width=device-width, initial-scale=1">
