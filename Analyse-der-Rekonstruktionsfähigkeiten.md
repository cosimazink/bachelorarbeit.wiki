Im Rahmen der Evaluation wurden drei UI-Elemente unterschiedlicher Komplexität aus der [Stripe-Webseite](https://stripe.com/de) extrahiert und mithilfe der prototypischen Browsererweiterung als Webkomponenten rekonstruieren lassen. Als Eingabekontext dienten eine strukturierte JSON-Payload sowie ein Screenshot. Ein zusätzlicher Nutzerhinweis wurde bewusst nicht verwendet.

## Leichtes Element:
### Charakteristik:
- Einfacher Link mit Text und SVG-Icon
- Hover-Interaktion: vollständiger Pfeil erscheint
### Ergebnis:
- Hohe visuelle Annäherung (Farbe, Typografie, Abstände)
- Abweichung bei SVG-Darstellung (Pfeilspitze/Stiel falsch positioniert)
- Hover-Logik nur teilweise korrekt übernommen
- Zusätzliche Interaktion (vertikale Verschiebung beim Klick)
- Umsetzung als Custom Element mit Shadow DOM
### Fazit:
Strukturell korrekt rekonstruiert, Detailabweichungen bei kleinen visuellen Elementen.

<br>
<img width="216" height="57" alt="UI-Element-leicht" src="https://github.com/user-attachments/assets/1dae9e85-6056-4f5b-bcb7-4d8bc3c90ef4" />
<br>Originales UI-Element <br>

<img width="230" height="57" alt="UI-Element-leicht-Rekonstruktion" src="https://github.com/user-attachments/assets/38b8dbd3-07d1-4f80-ad27-5b2303be6cfe" />
<br>Rekonstruiertes UI-Element

### Payload:
```
{
  "attributes": {
    "data-active": "",
    "data-analytics-label": "global_nav__contact_sales",
    "href": "/de/contact/sales"
  },
  "boundingClientRect": {
    "bottom": 64,
    "height": 40,
    "left": 1270.078125,
    "right": 1476.5,
    "top": 24,
    "width": 206.421875,
    "x": 1270.078125,
    "y": 24
  },
  "capturedAt": "2026-02-24T16:22:29.336Z",
  "classes": [
    "hds-button",
    "navigation-cta-button",
    "navigation-item__contact-sales",
    "hds-button--primary"
  ],
  "id": null,
  "innerText": "Sales-Team kontaktieren",
  "outerHTML": "<a class=\"hds-button navigation-cta-button navigation-item__contact-sales hds-button--primary\" href=\"/de/contact/sales\" data-analytics-label=\"global_nav__contact_sales\" tabindex=\"0\" data-active=\"\">Sales-Team kontaktieren<svg class=\"hds-icon hds-icon-hover-arrow\" width=\"10\" height=\"10\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\"><path d=\"M0.5 5.5h7\"></path><path d=\"M1.5 1.5l4 4-4 4\"></path></svg></a>",
  "parent": {
    "classes": [
      "hds-navigation-menu__item",
      "navigation-item"
    ],
    "tagName": "LI"
  },
  "selectorHint": "nav.hds-navigation-menu.navigation-menu > ul.navigation-buttons > li.hds-navigation-menu__item.navigation-item:nth-of-type(2) > a.hds-button.navigation-cta-button",
  "states": {
    "focus": {
      "alignItems": "center",
      "backgroundColor": "rgb(64, 50, 200)",
      "backgroundImage": "none",
      "backgroundPosition": "0% 0%",
      "backgroundRepeat": "repeat",
      "backgroundSize": "auto",
      "border": "0px none rgb(255, 255, 255)",
      "borderBottom": "0px none rgb(255, 255, 255)",
      "borderLeft": "0px none rgb(255, 255, 255)",
      "borderRadius": "4px",
      "borderRight": "0px none rgb(255, 255, 255)",
      "borderTop": "0px none rgb(255, 255, 255)",
      "bottom": "auto",
      "boxShadow": "none",
      "boxSizing": "border-box",
      "color": "rgb(255, 255, 255)",
      "columnGap": "8px",
      "cursor": "pointer",
      "display": "flex",
      "flexDirection": "row",
      "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
      "fontSize": "14px",
      "fontStyle": "normal",
      "fontWeight": "400",
      "gap": "8px",
      "gridColumn": "auto",
      "gridRow": "auto",
      "gridTemplateColumns": "none",
      "gridTemplateRows": "none",
      "height": "40px",
      "justifyContent": "normal",
      "left": "auto",
      "letterSpacing": "normal",
      "lineHeight": "14px",
      "margin": "0px",
      "marginBottom": "0px",
      "marginLeft": "0px",
      "marginRight": "0px",
      "marginTop": "0px",
      "opacity": "1",
      "overflow": "visible",
      "overflowX": "visible",
      "overflowY": "visible",
      "padding": "12.5px 20px 13.5px",
      "paddingBottom": "13.5px",
      "paddingLeft": "20px",
      "paddingRight": "20px",
      "paddingTop": "12.5px",
      "position": "static",
      "right": "auto",
      "rowGap": "8px",
      "textAlign": "start",
      "textDecoration": "none",
      "textTransform": "none",
      "top": "auto",
      "transform": "none",
      "transition": "background-color 0.3s cubic-bezier(0.25, 1, 0.5, 1), color 0.3s cubic-bezier(0.25, 1, 0.5, 1), border 0.3s cubic-bezier(0.25, 1, 0.5, 1)",
      "whiteSpace": "nowrap",
      "width": "206.422px",
      "zIndex": "auto"
    },
    "hover": {
      "alignItems": "center",
      "backgroundColor": "rgb(64, 50, 200)",
      "backgroundImage": "none",
      "backgroundPosition": "0% 0%",
      "backgroundRepeat": "repeat",
      "backgroundSize": "auto",
      "border": "0px none rgb(255, 255, 255)",
      "borderBottom": "0px none rgb(255, 255, 255)",
      "borderLeft": "0px none rgb(255, 255, 255)",
      "borderRadius": "4px",
      "borderRight": "0px none rgb(255, 255, 255)",
      "borderTop": "0px none rgb(255, 255, 255)",
      "bottom": "auto",
      "boxShadow": "none",
      "boxSizing": "border-box",
      "color": "rgb(255, 255, 255)",
      "columnGap": "8px",
      "cursor": "pointer",
      "display": "flex",
      "flexDirection": "row",
      "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
      "fontSize": "14px",
      "fontStyle": "normal",
      "fontWeight": "400",
      "gap": "8px",
      "gridColumn": "auto",
      "gridRow": "auto",
      "gridTemplateColumns": "none",
      "gridTemplateRows": "none",
      "height": "40px",
      "justifyContent": "normal",
      "left": "auto",
      "letterSpacing": "normal",
      "lineHeight": "14px",
      "margin": "0px",
      "marginBottom": "0px",
      "marginLeft": "0px",
      "marginRight": "0px",
      "marginTop": "0px",
      "opacity": "1",
      "overflow": "visible",
      "overflowX": "visible",
      "overflowY": "visible",
      "padding": "12.5px 20px 13.5px",
      "paddingBottom": "13.5px",
      "paddingLeft": "20px",
      "paddingRight": "20px",
      "paddingTop": "12.5px",
      "position": "static",
      "right": "auto",
      "rowGap": "8px",
      "textAlign": "start",
      "textDecoration": "none",
      "textTransform": "none",
      "top": "auto",
      "transform": "none",
      "transition": "background-color 0.3s cubic-bezier(0.25, 1, 0.5, 1), color 0.3s cubic-bezier(0.25, 1, 0.5, 1), border 0.3s cubic-bezier(0.25, 1, 0.5, 1)",
      "whiteSpace": "nowrap",
      "width": "206.422px",
      "zIndex": "auto"
    }
  },
  "styles": {
    "alignItems": "center",
    "backgroundColor": "rgb(64, 50, 200)",
    "backgroundImage": "none",
    "backgroundPosition": "0% 0%",
    "backgroundRepeat": "repeat",
    "backgroundSize": "auto",
    "border": "0px none rgb(255, 255, 255)",
    "borderBottom": "0px none rgb(255, 255, 255)",
    "borderLeft": "0px none rgb(255, 255, 255)",
    "borderRadius": "4px",
    "borderRight": "0px none rgb(255, 255, 255)",
    "borderTop": "0px none rgb(255, 255, 255)",
    "bottom": "auto",
    "boxShadow": "none",
    "boxSizing": "border-box",
    "color": "rgb(255, 255, 255)",
    "columnGap": "8px",
    "cursor": "pointer",
    "display": "flex",
    "flexDirection": "row",
    "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
    "fontSize": "14px",
    "fontStyle": "normal",
    "fontWeight": "400",
    "gap": "8px",
    "gridColumn": "auto",
    "gridRow": "auto",
    "gridTemplateColumns": "none",
    "gridTemplateRows": "none",
    "height": "40px",
    "justifyContent": "normal",
    "left": "auto",
    "letterSpacing": "normal",
    "lineHeight": "14px",
    "margin": "0px",
    "marginBottom": "0px",
    "marginLeft": "0px",
    "marginRight": "0px",
    "marginTop": "0px",
    "opacity": "1",
    "overflow": "visible",
    "overflowX": "visible",
    "overflowY": "visible",
    "padding": "12.5px 20px 13.5px",
    "paddingBottom": "13.5px",
    "paddingLeft": "20px",
    "paddingRight": "20px",
    "paddingTop": "12.5px",
    "position": "static",
    "right": "auto",
    "rowGap": "8px",
    "textAlign": "start",
    "textDecoration": "none",
    "textTransform": "none",
    "top": "auto",
    "transform": "none",
    "transition": "background-color 0.3s cubic-bezier(0.25, 1, 0.5, 1), color 0.3s cubic-bezier(0.25, 1, 0.5, 1), border 0.3s cubic-bezier(0.25, 1, 0.5, 1)",
    "whiteSpace": "nowrap",
    "width": "206.422px",
    "zIndex": "auto"
  },
  "tagName": "A",
  "version": "prototype01.v2"
}
```

### Generierter Code:
```
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Navigation CTA Button</title>
  <style>
    :root{color-scheme:light;}
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial,sans-serif;margin:24px;background:#fff;}
    .stage{display:flex;justify-content:flex-end;align-items:flex-start;gap:16px;max-width:1480px;}
  </style>
</head>
<body>
  <div class="stage">
    <nav-cta-button label="Sales-Team kontaktieren" href="/de/contact/sales" data-analytics-label="global_nav__contact_sales" data-active></nav-cta-button>
  </div>

  <script>
    (() => {
      const clamp = (v, a, b) => Math.max(a, Math.min(b, v));

      class NavCtaButton extends HTMLElement {
        static get observedAttributes(){return ['label','href','data-analytics-label','data-active','disabled'];}
        constructor(){
          super();
          this.attachShadow({mode:'open'});
          this.shadowRoot.innerHTML = `
            <style>
              :host{display:inline-block;}
              a{
                box-sizing:border-box;
                display:flex;
                flex-direction:row;
                align-items:center;
                gap:8px;
                height:40px;
                padding:12.5px 20px 13.5px;
                border-radius:4px;
                border:0;
                text-decoration:none;
                white-space:nowrap;
                cursor:pointer;
                user-select:none;
                -webkit-tap-highlight-color:transparent;

                font-family:sohne-var, "SF Pro Display", system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
                font-size:14px;
                font-style:normal;
                font-weight:400;
                line-height:14px;
                letter-spacing:normal;

                color:rgb(255,255,255);
                background-color:rgb(64,50,200);
                transition: background-color 0.3s cubic-bezier(0.25, 1, 0.5, 1),
                            color 0.3s cubic-bezier(0.25, 1, 0.5, 1),
                            border 0.3s cubic-bezier(0.25, 1, 0.5, 1),
                            transform 0.12s ease;
              }

              /* Hover/focus visual closely matching snapshot (same background) */
              a:hover,
              a:focus-visible{
                background-color:rgb(64,50,200);
                color:rgb(255,255,255);
              }

              /* Subtle press */
              a:active{transform:translateY(1px);}

              /* Accessible focus ring without changing the measured styles too much */
              a:focus-visible{outline:2px solid rgba(64,50,200,0.35); outline-offset:3px;}

              /* Arrow */
              svg{display:block; width:10px; height:10px; flex:0 0 auto;}
              .arrow{transition: transform 0.3s cubic-bezier(0.25, 1, 0.5, 1);}
              a:hover .arrow, a:focus-visible .arrow{transform:translateX(2px);}

              /* Disabled */
              :host([disabled]) a{
                pointer-events:none;
                opacity:0.55;
              }
            </style>

            <a part="button" class="hds-button navigation-cta-button navigation-item__contact-sales hds-button--primary" tabindex="0">
              <span part="label" id="label"></span>
              <svg class="hds-icon hds-icon-hover-arrow arrow" viewBox="0 0 10 10" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true" focusable="false">
                <path d="M0.5 5.5h7"></path>
                <path d="M1.5 1.5l4 4-4 4"></path>
              </svg>
            </a>
          `;

          this.$a = this.shadowRoot.querySelector('a');
          this.$label = this.shadowRoot.querySelector('#label');

          // keep keyboard activation consistent
          this.$a.addEventListener('keydown', (e) => {
            if (this.hasAttribute('disabled')) return;
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              this.$a.click();
            }
          });
        }

        connectedCallback(){
          if (!this.hasAttribute('role')) this.setAttribute('role','navigation');
          this._sync();
        }

        attributeChangedCallback(){this._sync();}

        _sync(){
          const label = this.getAttribute('label') ?? this.textContent?.trim() ?? 'Sales-Team kontaktieren';
          const href = this.getAttribute('href') ?? '#';
          this.$label.textContent = label;
          this.$a.setAttribute('href', href);

          const analytics = this.getAttribute('data-analytics-label');
          if (analytics != null) this.$a.setAttribute('data-analytics-label', analytics);
          else this.$a.removeAttribute('data-analytics-label');

          if (this.hasAttribute('data-active')) this.$a.setAttribute('data-active','');
          else this.$a.removeAttribute('data-active');

          // When disabled, prevent navigation
          if (this.hasAttribute('disabled')) {
            this.$a.setAttribute('aria-disabled','true');
            this.$a.setAttribute('tabindex','-1');
            this.$a.removeAttribute('href');
          } else {
            this.$a.removeAttribute('aria-disabled');
            this.$a.setAttribute('tabindex','0');
            this.$a.setAttribute('href', href);
          }

          // Approximate width from snapshot if used standalone; allow natural sizing otherwise
          // Keep minimal: set min-width to match captured 206px when label matches.
          const shouldMatch = label.length >= 10;
          this.$a.style.minWidth = shouldMatch ? '206.422px' : '';
        }
      }

      customElements.define('nav-cta-button', NavCtaButton);
    })();
  </script>
</body>
</html>
```

## Mittleres Element:

### Charakteristik:
- Mehrere Input-Felder
- Checkbox
- Primär- und Sekundärbuttons
- Mehrere Hover-Zustände
- Validierungslogik (Button erst aktiv bei ausgefüllten Feldern)
### Ergebnis:
- Struktur weitgehend korrekt
- Schriftgewichte stärker als im Original
- Abstände teilweise reduziert
- Hover-Effekte nur teilweise korrekt
- Button-Deaktivierung funktional korrekt übernommen
- Styles teilweise neu interpretiert
### Fazit:
Gute strukturelle Reproduktion, jedoch Abweichungen bei feinen visuellen und interaktiven Details. <br>


<img width="553" height="660" alt="Bildschirmfoto 2026-02-25 um 10 49 22" src="https://github.com/user-attachments/assets/7b8a1bf2-ab0d-45e1-a6a1-aeccf7abd660" />
<br>Originales UI-Element <br>

<img width="553" height="635" alt="Bildschirmfoto 2026-02-25 um 11 02 54" src="https://github.com/user-attachments/assets/9b830da3-a905-4e11-b8c5-baef4172e55a" />
<br>Rekonstruiertes UI-Element

### Payload:
```
{
  "attributes": {},
  "boundingClientRect": {
    "bottom": 880.546875,
    "height": 804.546875,
    "left": 591.5,
    "right": 1131.5,
    "top": 76,
    "width": 540,
    "x": 591.5,
    "y": 76
  },
  "capturedAt": "2026-02-25T10:15:08.578Z",
  "classes": [
    "db-RegisterAndLoginLayout-formContainer",
    "⚙",
    "rs-2",
    "as-27",
    "as-28",
    "as-29",
    "as-2a",
    "as-2b",
    "as-i",
    "as-2c",
    "as-2d",
    "as-2e",
    "as-2f",
    "as-2g",
    "as-2h",
    "⚙z9n5cf"
  ],
  "id": null,
  "innerText": "Bei Ihrem Konto anmelden\nE-Mail-Adresse\nPasswort\nPasswort vergessen?\nAuf diesem Gerät angemeldet bleiben\nAnmelden\nODER\nMit Google anmelden\nMit Passkey anmelden\nMit SSO anmelden\nNeu bei Stripe?\nKonto erstellen",
  "outerHTML": "<div class=\"db-RegisterAndLoginLayout-formContainer ⚙ rs-2 as-27 as-28 as-29 as-2a as-2b as-i as-2c as-2d as-2e as-2f as-2g as-2h ⚙z9n5cf\"><div class=\"db-RegisterAndLoginLayout-card ⚙ rs-5 as-2i as-2j as-2k as-d as-2l ⚙14puern\" style=\"height: 646px;\"><div><div class=\"Box-root Box-hideIfEmpty\"><div class=\"⚙ as-2m as-2n as-2o as-2p as-2q ⚙sywv25\"><div><div class=\"Box-root Padding-horizontal--0\"><div role=\"main\"><div class=\"⚙  rs-2 as-2r as-2s as-2t as-2b ⚙w0fwqr\"><div class=\"⚙ rs-2 as-2b as-2u ⚙bitx8m\"><span class=\"Text-color--dark Text-fontSize--20 Text-fontWeight--regular Text-lineHeight--28 Text-numericSpacing--proportional Text-typeface--base Text-wrap--wrap Text-display--inline\"><div class=\"db-LoginTitle--v4\"><span>Bei Ihrem Konto anmelden</span></div></span><form novalidate=\"\"><div data-testid=\"login-fields-sail-next\" class=\"⚙\" style=\"opacity: 1;\"><div class=\"db-Login-fields Box-root Padding-bottom--12\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\"><div class=\"Box-root Box-hideIfEmpty\" style=\"pointer-events: auto;\"><div class=\"db-Login-field Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\" style=\"margin-left: -12px; margin-top: -12px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><label for=\"email\"><span class=\"db-Login-fieldLabel db-Login-fieldLabel--clickable Text-color--default Text-fontSize--14 Text-fontWeight--medium Text-lineHeight--20 Text-numericSpacing--proportional Text-typeface--base Text-wrap--wrap Text-display--inline\"><div class=\"⚙ rs-2 as-2v as-2w as-2x as-2y ⚙1x6emjg\"><span class=\"⚙  as-2z ⚙rq0aea\"><span>E-Mail-Adresse</span></span></div></span></label></div><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div class=\"PressableCore PressableCore--cursor--text PressableCore--height--jumbo PressableCore--radius--all PressableCore--width PressableCore--width--maximized PressableField TextInput Box-root Flex-inlineFlex\" style=\"background-color: rgb(255, 255, 255); box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(60, 66, 87, 0.16) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px;\"><div class=\"PressableCore-base Box-root\"><input autocomplete=\"username email\" data-testid=\"login-email-input\" tabindex=\"1\" aria-invalid=\"false\" id=\"email\" name=\"email\" placeholder=\"\" type=\"email\" aria-label=\"email input\" aria-required=\"true\" required=\"\" class=\"Input Input--nowrap PressableContext Padding-horizontal--16 Padding-vertical--8 PressableContext--cursor--text PressableContext--display--inlineFlex PressableContext--fontLineHeight--28 PressableContext--fontSize--16 PressableContext--fontWeight--regular PressableContext--height PressableContext--height--jumbo PressableContext--radius--all PressableContext--width PressableContext--width--maximized TextInput-element TextInput-element--align--left PressableContext Padding-horizontal--16 Padding-vertical--8 PressableContext--cursor--text PressableContext--display--inlineFlex PressableContext--fontLineHeight--28 PressableContext--fontSize--16 PressableContext--fontWeight--regular PressableContext--height PressableContext--height--jumbo PressableContext--radius--all PressableContext--width PressableContext--width--maximized\" value=\"\" style=\"color: rgb(60, 66, 87);\"></div><div class=\"PressableCore-overlay PressableCore-overlay--extendBy1 Box-root Box-background--white\"></div></div></div></div></div></div><div class=\"Box-root Box-hideIfEmpty\" style=\"pointer-events: auto;\"><div class=\"Box-root Padding-top--20\"></div></div><div class=\"Box-root Box-hideIfEmpty\" style=\"pointer-events: auto;\"><div class=\"Box-root Flex-flex\"><div data-auto-transform-content=\"true\" style=\"--auto-translate-x: 0px; --auto-translate-y: 0px; --auto-scale-x: 1; --auto-scale-y: 1; transform: translate3d(var(--auto-translate-x), var(--auto-translate-y), 0) scale(var(--auto-scale-x), var(--auto-scale-y)); transform-origin: 0% 0%; will-change: transform; width: 100%;\" class=\"\"><div class=\"db-Login-field Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\" style=\"margin-left: -12px; margin-top: -12px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><label for=\"old-password\"><span class=\"db-Login-fieldLabel db-Login-fieldLabel--clickable Text-color--default Text-fontSize--14 Text-fontWeight--medium Text-lineHeight--20 Text-numericSpacing--proportional Text-typeface--base Text-wrap--wrap Text-display--inline\"><div class=\"Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--row Flex-justifyContent--spaceBetween Flex-wrap--nowrap\" style=\"margin-left: -4px; margin-top: -4px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--4 Margin-left--4\" style=\"pointer-events: auto;\"><span>Passwort</span></div><div class=\"Box-root Box-hideIfEmpty Margin-top--4 Margin-left--4\" style=\"pointer-events: auto;\"><a name=\"reset\" tabindex=\"3\" class=\"UnstyledLink ButtonLink db-EmailPasswordInput--buttonLink Flex-flex\" href=\"/reset\"><div class=\"Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row\" style=\"position: relative;\"><div aria-hidden=\"true\" class=\"TextAligner Box-root\" style=\"line-height: 20px; font-size: 14px; flex: 0 0 auto;\"></div><div class=\"Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row Flex-justifyContent--flexStart\" style=\"line-height: 0; flex: 1 1 auto;\"><span class=\"ButtonLink-label Text-color--blue Text-fontSize--14 Text-fontWeight--medium Text-lineHeight--20 Text-numericSpacing--proportional Text-typeface--base Text-wrap--noWrap Text-display--block\" style=\"margin-top: -1px;\"><span class=\"\">Passwort vergessen?</span></span></div></div></a></div></div></div></span></label></div><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div style=\"width: 100%;\" class=\"\"><div class=\"PressableCore PressableCore--cursor--text PressableCore--height--jumbo PressableCore--radius--all PressableCore--width PressableCore--width--maximized PressableField TextInput db-RegisterTextInputWithVisibilityToggle--hidden Box-root Flex-inlineFlex\" style=\"background-color: rgb(255, 255, 255); box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(60, 66, 87, 0.16) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px;\"><div class=\"PressableCore-base Box-root\"><input autocomplete=\"current-password\" data-testid=\"login-password-input\" tabindex=\"2\" aria-invalid=\"false\" id=\"old-password\" name=\"password\" placeholder=\"\" type=\"password\" aria-label=\"password input\" aria-required=\"false\" class=\"Input Input--nowrap PressableContext Padding-horizontal--16 Padding-vertical--8 PressableContext--cursor--text PressableContext--display--inlineFlex PressableContext--fontLineHeight--28 PressableContext--fontSize--16 PressableContext--fontWeight--regular PressableContext--height PressableContext--height--jumbo PressableContext--radius--all PressableContext--width PressableContext--width--maximized TextInput-element TextInput-element--align--left\" value=\"\" style=\"color: rgb(60, 66, 87);\"></div><div class=\"PressableCore-overlay PressableCore-overlay--extendBy1 Box-root Box-background--white\"></div></div></div></div></div></div><div class=\"Box-root Padding-top--16\"></div></div></div><div class=\"Box-root Flex-flex\"><div data-auto-transform-content=\"true\" style=\"--auto-translate-x: 0px; --auto-translate-y: 0px; --auto-scale-x: 1; --auto-scale-y: 1; transform: translate3d(var(--auto-translate-x), var(--auto-translate-y), 0) scale(var(--auto-scale-x), var(--auto-scale-y)); transform-origin: 0% 0%; will-change: transform; width: 100%;\"><div class=\"db-Login-field Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\" style=\"margin-left: -12px; margin-top: -12px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div class=\"db-EmailPasswordCheckbox Box-root\"><div class=\"PressableControlLabel Checkbox Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row\" style=\"position: relative;\"><div aria-hidden=\"true\" class=\"TextAligner Box-root\" style=\"line-height: 20px; font-size: 14px; flex: 0 0 auto;\"></div><div class=\"Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row Flex-justifyContent--flexStart\" style=\"line-height: 0; flex: 1 1 auto;\"><div class=\"PressableCore PressableCore--cursor--pointer PressableCore--width PressableControl Box-root Flex-inlineFlex\" style=\"background-color: rgb(99, 91, 255); height: 14px; box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.12) 0px 1px 1px 0px, rgba(69, 56, 255, 0.8) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(60, 66, 87, 0.08) 0px 2px 5px 0px; border-radius: 4px; min-width: 14px; width: 14px; transform: translateY(2.07px);\"><div class=\"PressableCore-base Box-root\"><div class=\"Box-root Flex-flex\" style=\"color: rgb(255, 255, 255);\"><input data-db-analytics-name=\"email_password_input_remember_me_checkbox\" tabindex=\"4\" aria-invalid=\"false\" class=\"Checkbox-source PressableContext PressableContext--cursor--pointer PressableContext--display--inlineFlex PressableContext--fontLineHeight--20 PressableContext--fontSize--14 PressableContext--fontWeight--regular PressableContext--height PressableContext--width\" id=\"checkbox1\" type=\"checkbox\" checked=\"\"><div class=\"SVGInline SVGInline--cleaned SVG Checkbox-mark Checkbox-mark--visible Icon-color Icon-color--inherit Box-root Flex-flex\"><svg xmlns=\"http://www.w3.org/2000/svg\" width=\"14\" height=\"14\" viewBox=\"0 0 14 14\" class=\"SVGInline-svg SVGInline--cleaned-svg SVG-svg Checkbox-mark-svg Checkbox-mark--visible-svg Icon-color-svg Icon-color--inherit-svg\"><path d=\"M10.346 3.301a.929.929 0 0 1 1.37 0 1.076 1.076 0 0 1 0 1.456l-4.64 4.94a.929.929 0 0 1-1.37 0L3.284 7.123a1.076 1.076 0 0 1 0-1.456.929.929 0 0 1 1.37 0L6.39 7.513l3.955-4.212z\"></path></svg></div></div></div><div class=\"PressableCore-overlay PressableCore-overlay--extendBy1 Box-root Box-background--white\" style=\"border-radius: 4px;\"></div></div><div class=\"Box-root Padding-left--8\"><span class=\"Text-color--default Text-fontSize--14 Text-fontWeight--medium Text-lineHeight--20 Text-numericSpacing--proportional Text-typeface--base Text-wrap--wrap Text-display--block\" style=\"margin-top: -1px;\"><label class=\"PressableControlLabel-label\" for=\"checkbox1\">Auf diesem Gerät angemeldet bleiben</label></span></div></div></div></div></div></div></div><div class=\"Box-root Padding-top--16\"></div></div></div></div><div class=\"Box-root Box-hideIfEmpty\" style=\"pointer-events: auto;\"><div data-auto-transform-content=\"true\" style=\"--auto-translate-x: 0px; --auto-translate-y: 0px; --auto-scale-x: 1; --auto-scale-y: 1; transform: translate3d(var(--auto-translate-x), var(--auto-translate-y), 0) scale(var(--auto-scale-x), var(--auto-scale-y)); transform-origin: 0% 0%; will-change: transform;\"><div class=\"db-Login-field Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\" style=\"margin-left: -12px; margin-top: -12px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div class=\"PressableCore PressableCore--height--jumbo PressableCore--radius--all PressableCore--width PressableCore--width--maximized PressableButton Button Button--color--blue Is--disabled Box-root Flex-inlineFlex\" style=\"background-color: rgb(99, 91, 255); box-shadow: rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.12) 0px 1px 1px 0px, rgba(69, 56, 255, 0.8) 0px 0px 0px 1px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(60, 66, 87, 0.08) 0px 2px 5px 0px;\"><div class=\"PressableCore-base Box-root\"><button data-db-analytics-name=\"email_password_input_sign_in_button\" data-db-analytics-label=\"Continue\" tabindex=\"5\" class=\"UnstyledLink Button-element PressableContext Padding-horizontal--16 Padding-vertical--8 PressableContext--display--inlineFlex PressableContext--fontLineHeight--28 PressableContext--fontSize--16 PressableContext--fontWeight--medium PressableContext--height PressableContext--height--jumbo PressableContext--radius--all PressableContext--width PressableContext--width--maximized\" disabled=\"\" type=\"submit\" style=\"color: rgb(255, 255, 255);\"><div class=\"Button-align Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row\" style=\"position: relative;\"><div aria-hidden=\"true\" class=\"TextAligner Box-root\" style=\"line-height: 28px; font-size: 16px; flex: 0 0 auto;\"></div><div class=\"Box-root Flex-flex Flex-alignItems--baseline Flex-direction--row Flex-justifyContent--center\" style=\"width: 100%; line-height: 0; flex: 1 1 auto;\"><span class=\"Button-label Text-color--white Text-fontSize--16 Text-fontWeight--medium Text-lineHeight--28 Text-numericSpacing--proportional Text-typeface--base Text-wrap--noWrap Text-display--block\" style=\"margin-top: -1px;\"><span>Anmelden</span></span></div></div></button></div><div class=\"PressableCore-overlay PressableCore-overlay--extendBy1 PressableCore-overlay--isVisible Box-root Box-background--white\"></div></div></div></div></div></div></div><div class=\"Box-root Box-hideIfEmpty\" style=\"pointer-events: auto;\"><div data-auto-transform-content=\"true\" style=\"--auto-translate-x: 0px; --auto-translate-y: 0px; --auto-scale-x: 1; --auto-scale-y: 1; transform: translate3d(var(--auto-translate-x), var(--auto-translate-y), 0) scale(var(--auto-scale-x), var(--auto-scale-y)); transform-origin: 0% 0%; will-change: transform;\" class=\"\"><div class=\"db-LoginRegisterDivider ⚙\"><span role=\"separator\" class=\"⚙  as-k as-30 as-31 as-32 as-33 as-34 as-35 as-36 as-37 ⚙m4zssy\"></span><span class=\"db-LoginRegisterDivider--text ⚙\"><span>Oder</span></span></div><div class=\"db-Login-field Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--flexStart Flex-wrap--nowrap\" style=\"margin-left: -12px; margin-top: -12px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div class=\"db-EmailPasswordInput--modeGroup  Box-root\" style=\"pointer-events: none;\"><div class=\"Box-root Flex-flex Flex-direction--column Flex-justifyContent--center Flex-wrap--nowrap\" style=\"margin-left: -8px; margin-top: -8px;\"><div class=\"Box-root Box-hideIfEmpty Margin-top--8 Margin-left--8\" style=\"pointer-events: auto;\"><a id=\"continue_with_google\" tabindex=\"6\" role=\"button\" class=\"⚙ rs-3 rs-4 rs-2 rs-6 rs-7 rs-8 as-1k as-1l as-1m as-2v as-23 as-38 as-2w as-39 as-2l as-e as-3a as-3b as-3c as-3d as-1q as-1r as-3e as-3f as-3g as-3h as-3i as-3j as-3k as-3l as-1t as-3m as-3n as-3o as-3p as-3q as-3r as-3s as-3t as-3u as-3v as-3w as-3x as-3y as-3z as-40 as-41 as-42 as-43 ⚙1cqk5u\" style=\"font-weight: 500; width: 100%;\"><svg width=\"16\" height=\"17\" viewBox=\"0 0 16 17\" fill=\"none\"><path d=\"M13.8824 7.41113H8.11768V9.72516H11.4231C11.3564 10.0945 11.2134 10.4465 11.0029 10.7595C10.7925 11.0726 10.5191 11.34 10.1995 11.5454V13.051H12.1665C12.7703 12.4802 13.2452 11.7912 13.5605 11.0286C14.0327 9.88636 14.0878 8.62111 13.8824 7.41113Z\" fill=\"#4285F4\"></path><path d=\"M8.11765 14.4996C9.76488 14.4996 11.1599 13.9718 12.1665 13.0506L10.1995 11.545C9.58012 11.9375 8.85452 12.1373 8.11765 12.1181C7.35471 12.1088 6.61379 11.8656 5.99848 11.4224C5.38317 10.9793 4.92424 10.3584 4.68585 9.64648H2.65015V11.1856C3.15915 12.1814 3.94 13.0187 4.9055 13.604C5.87099 14.1892 6.98311 14.4992 8.11765 14.4996Z\" fill=\"#34A853\"></path><path d=\"M4.68589 9.64706C4.42873 8.90009 4.42873 8.09081 4.68589 7.34384V5.79395H2.65019C2.22264 6.63065 2 7.55387 2 8.49004C2 9.42621 2.22264 10.3494 2.65019 11.1861L4.68589 9.64706Z\" fill=\"#FBBC04\"></path><path d=\"M8.11765 4.87211C8.98898 4.85751 9.83116 5.18027 10.4621 5.77064L12.2126 4.05185C11.5147 3.43218 10.6808 2.9789 9.77551 2.72723C8.87026 2.47556 7.91812 2.43227 6.99307 2.60073C6.06803 2.76919 5.19498 3.14487 4.44177 3.69857C3.68856 4.25226 3.07548 4.96907 2.65015 5.7933L4.68585 7.34371C4.92424 6.63182 5.38317 6.0109 5.99848 5.56776C6.61379 5.12461 7.35471 4.8814 8.11765 4.87211Z\" fill=\"#EA4335\"></path></svg><span>Mit Google anmelden</span></a></div><div class=\"Box-root Box-hideIfEmpty Margin-top--8 Margin-left--8\" style=\"pointer-events: auto;\"><a data-db-analytics-name=\"email_password_input_use_passkey_button\" tabindex=\"6\" id=\"toggle_passkey_mode\" role=\"button\" class=\"⚙ rs-3 rs-4 rs-2 rs-6 rs-7 rs-8 as-1k as-1l as-1m as-2v as-23 as-38 as-2w as-39 as-2l as-e as-3a as-3b as-3c as-3d as-1q as-i as-3e as-3f as-3g as-3h as-3i as-3j as-3k as-3l as-1t as-3m as-3n as-3o as-3p as-3q as-3r as-3s as-3t as-3u as-3v as-3w as-3x as-3y as-3z as-40 as-41 as-42 as-43 ⚙psy1wq\"><span>Mit Passkey anmelden</span></a></div><div class=\"Box-root Box-hideIfEmpty Margin-top--8 Margin-left--8\" style=\"pointer-events: auto;\"><a data-db-analytics-name=\"email_password_input_use_sso_link\" id=\"toggle_sso_mode\" tabindex=\"6\" role=\"button\" class=\"⚙ rs-3 rs-4 rs-2 rs-6 rs-7 rs-8 as-1k as-1l as-1m as-2v as-23 as-38 as-2w as-39 as-2l as-e as-3a as-3b as-3c as-3d as-1q as-i as-3e as-3f as-3g as-3h as-3i as-3j as-3k as-3l as-1t as-3m as-3n as-3o as-3p as-3q as-3r as-3s as-3t as-3u as-3v as-3w as-3x as-3y as-3z as-40 as-41 as-42 as-43 ⚙17xi745\"><span>Mit SSO anmelden</span></a></div></div></div></div><div class=\"Box-root Box-hideIfEmpty Margin-top--12 Margin-left--12\" style=\"pointer-events: auto;\"><div class=\"Box-root Padding-bottom--4\"></div></div></div></div></div></div></div></div></div></form></div><div class=\"⚙ rs-2 rs-4 as-2v as-38 as-2w as-44 as-45 as-46 as-47 as-48 as-49 as-g as-4a as-4b as-4c as-4d ⚙1k0bb9o\">Neu bei Stripe? <a href=\"/register\" class=\"⚙ as-4e as-1m as-4f as-4g ⚙qic1vt\">Konto erstellen</a></div></div></div></div></div></div></div></div></div><div class=\"⚙ as-4h as-4i ⚙dz6y2d\"></div></div>",
  "parent": {
    "classes": [
      "db-RegisterAndLoginLayout-contentWrapper",
      "Box-root"
    ],
    "tagName": "DIV"
  },
  "selectorHint": "div.⚙ > div.db-RegisterAndLoginLayout.db-RegisterAndLoginLayout--login:nth-of-type(1) > div.db-RegisterAndLoginLayout-contentWrapper.Box-root:nth-of-type(5) > div.db-RegisterAndLoginLayout-formContainer.⚙",
  "states": {
    "focus": null,
    "hover": {
      "alignItems": "normal",
      "backgroundColor": "rgba(0, 0, 0, 0)",
      "backgroundImage": "none",
      "backgroundPosition": "0% 0%",
      "backgroundRepeat": "repeat",
      "backgroundSize": "auto",
      "border": "0px none rgb(65, 69, 82)",
      "borderBottom": "0px none rgb(65, 69, 82)",
      "borderLeft": "0px none rgb(65, 69, 82)",
      "borderRadius": "0px",
      "borderRight": "0px none rgb(65, 69, 82)",
      "borderTop": "0px none rgb(65, 69, 82)",
      "bottom": "auto",
      "boxShadow": "none",
      "boxSizing": "border-box",
      "color": "rgb(65, 69, 82)",
      "columnGap": "normal",
      "cursor": "auto",
      "display": "flex",
      "flexDirection": "column",
      "fontFamily": "sohne-var, sohne-woff, \"Helvetica Neue\", Arial, sans-serif",
      "fontSize": "14px",
      "fontStyle": "normal",
      "fontWeight": "300",
      "gap": "normal",
      "gridColumn": "auto",
      "gridRow": "auto",
      "gridTemplateColumns": "none",
      "gridTemplateRows": "none",
      "height": "804.547px",
      "justifyContent": "normal",
      "left": "auto",
      "letterSpacing": "normal",
      "lineHeight": "normal",
      "margin": "0px",
      "marginBottom": "0px",
      "marginLeft": "0px",
      "marginRight": "0px",
      "marginTop": "0px",
      "opacity": "1",
      "overflow": "visible",
      "overflowX": "visible",
      "overflowY": "visible",
      "padding": "79.28px 0px",
      "paddingBottom": "79.28px",
      "paddingLeft": "0px",
      "paddingRight": "0px",
      "paddingTop": "79.28px",
      "position": "static",
      "right": "auto",
      "rowGap": "normal",
      "textAlign": "start",
      "textDecoration": "none",
      "textTransform": "none",
      "top": "auto",
      "transform": "none",
      "transition": "all",
      "whiteSpace": "normal",
      "width": "540px",
      "zIndex": "auto"
    }
  },
  "styles": {
    "alignItems": "normal",
    "backgroundColor": "rgba(0, 0, 0, 0)",
    "backgroundImage": "none",
    "backgroundPosition": "0% 0%",
    "backgroundRepeat": "repeat",
    "backgroundSize": "auto",
    "border": "0px none rgb(65, 69, 82)",
    "borderBottom": "0px none rgb(65, 69, 82)",
    "borderLeft": "0px none rgb(65, 69, 82)",
    "borderRadius": "0px",
    "borderRight": "0px none rgb(65, 69, 82)",
    "borderTop": "0px none rgb(65, 69, 82)",
    "bottom": "auto",
    "boxShadow": "none",
    "boxSizing": "border-box",
    "color": "rgb(65, 69, 82)",
    "columnGap": "normal",
    "cursor": "auto",
    "display": "flex",
    "flexDirection": "column",
    "fontFamily": "sohne-var, sohne-woff, \"Helvetica Neue\", Arial, sans-serif",
    "fontSize": "14px",
    "fontStyle": "normal",
    "fontWeight": "300",
    "gap": "normal",
    "gridColumn": "auto",
    "gridRow": "auto",
    "gridTemplateColumns": "none",
    "gridTemplateRows": "none",
    "height": "804.547px",
    "justifyContent": "normal",
    "left": "auto",
    "letterSpacing": "normal",
    "lineHeight": "normal",
    "margin": "0px",
    "marginBottom": "0px",
    "marginLeft": "0px",
    "marginRight": "0px",
    "marginTop": "0px",
    "opacity": "1",
    "overflow": "visible",
    "overflowX": "visible",
    "overflowY": "visible",
    "padding": "79.28px 0px",
    "paddingBottom": "79.28px",
    "paddingLeft": "0px",
    "paddingRight": "0px",
    "paddingTop": "79.28px",
    "position": "static",
    "right": "auto",
    "rowGap": "normal",
    "textAlign": "start",
    "textDecoration": "none",
    "textTransform": "none",
    "top": "auto",
    "transform": "none",
    "transition": "all",
    "whiteSpace": "normal",
    "width": "540px",
    "zIndex": "auto"
  },
  "tagName": "DIV",
  "version": "prototype01.v2"
}
```

### Generierter Code:
```
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Login Card (Web Component)</title>
  <style>
    :root{
      --page-bg1:#ff7a59;
      --page-bg2:#8a5cff;
      --page-bg3:#ff4fd8;
      --card-border:#e6e8ee;
      --card-bg:#ffffff;
      --text:#2f3340;
      --muted:#6b7280;
      --field-border: rgba(60,66,87,.16);
      --field-border-hover: rgba(60,66,87,.24);
      --focus: rgba(99,91,255,.35);
      --brand:#635bff;
      --btn-disabled:#b6b4ff;
      --btn-disabled-text:#ffffff;
      --divider:#e8e9f1;
      --footer-bg:#f6f7fb;
    }

    html,body{height:100%}
    body{
      margin:0;
      font-family: sohne-var, sohne-woff, "Helvetica Neue", Arial, sans-serif;
      color:var(--text);
      background:
        radial-gradient(1200px 700px at 10% 0%, rgba(255,255,255,.55), rgba(255,255,255,0) 55%),
        radial-gradient(900px 650px at 90% 10%, rgba(255,255,255,.45), rgba(255,255,255,0) 55%),
        radial-gradient(900px 650px at 50% 100%, rgba(255,255,255,.35), rgba(255,255,255,0) 60%),
        linear-gradient(135deg, var(--page-bg1), var(--page-bg2) 55%, var(--page-bg3));
      display:grid;
      place-items:center;
      padding:48px 16px;
      box-sizing:border-box;
    }

    stripe-login-card{width:min(540px, 100%);}
  </style>
</head>
<body>
  <stripe-login-card></stripe-login-card>

  <script>
    class StripeLoginCard extends HTMLElement {
      constructor(){
        super();
        this.attachShadow({mode:'open'});
        this.shadowRoot.innerHTML = `
          <style>
            :host{display:block;}
            .wrap{
              padding: 76px 0; /* approx from capture */
              display:flex;
              flex-direction:column;
              align-items:center;
            }
            .card{
              width: 100%;
              max-width: 540px;
              background: var(--card-bg);
              border: 1px solid var(--card-border);
              border-radius: 10px;
              box-shadow: 0 6px 24px rgba(50,50,93,.07), 0 2px 6px rgba(0,0,0,.06);
              overflow:hidden;
            }
            .content{
              padding: 34px 44px 22px;
              box-sizing:border-box;
            }
            h1{
              margin: 2px 0 24px;
              font-size: 28px;
              line-height: 34px;
              font-weight: 600;
              letter-spacing: -0.02em;
              color: #2f3340;
            }
            .field{margin-top: 18px;}
            .labelRow{
              display:flex;
              align-items:baseline;
              justify-content:space-between;
              gap:12px;
              margin-bottom: 8px;
            }
            label{
              font-size:14px;
              font-weight:600;
              color:#3c4257;
            }
            a.link{
              font-size:14px;
              font-weight:600;
              color: var(--brand);
              text-decoration:none;
              white-space:nowrap;
            }
            a.link:hover{text-decoration:underline;}

            .input{
              width:100%;
              height:44px;
              border-radius:6px;
              border:1px solid var(--field-border);
              padding: 0 14px;
              font-size:16px;
              color:#3c4257;
              outline:none;
              box-sizing:border-box;
              background:#fff;
              transition: box-shadow .15s ease, border-color .15s ease;
            }
            .input:hover{border-color: var(--field-border-hover);}
            .input:focus{
              border-color: rgba(99,91,255,.55);
              box-shadow: 0 0 0 3px var(--focus);
            }

            .checkRow{
              margin-top: 14px;
              display:flex;
              align-items:center;
              gap:10px;
              user-select:none;
            }
            .checkWrap{display:flex; align-items:center; gap:10px;}
            input[type="checkbox"]{
              width: 16px;
              height: 16px;
              accent-color: var(--brand);
              cursor:pointer;
            }
            .checkLabel{
              font-size:14px;
              font-weight:600;
              color:#3c4257;
              cursor:pointer;
            }

            .primary{
              margin-top: 18px;
              width:100%;
              height: 46px;
              border-radius: 7px;
              border: 1px solid rgba(99,91,255,.25);
              background: var(--btn-disabled);
              color: var(--btn-disabled-text);
              font-size: 16px;
              font-weight: 700;
              letter-spacing: .01em;
              cursor:not-allowed;
              opacity: 1;
              box-shadow: 0 1px 0 rgba(0,0,0,.03);
            }

            .divider{
              display:flex;
              align-items:center;
              gap:14px;
              margin: 14px 0 14px;
              color:#6b7280;
              font-size:12px;
              font-weight:700;
              letter-spacing:.08em;
            }
            .divider:before, .divider:after{
              content:"";
              height:1px;
              background: var(--divider);
              flex:1;
            }

            .altBtn{
              width:100%;
              height:44px;
              border-radius:7px;
              border:1px solid #dfe3eb;
              background:#fff;
              color:#3c4257;
              font-size:16px;
              font-weight:600;
              display:flex;
              align-items:center;
              justify-content:center;
              gap:10px;
              cursor:pointer;
              transition: background-color .15s ease, border-color .15s ease, box-shadow .15s ease;
            }
            .altBtn + .altBtn{margin-top: 10px;}
            .altBtn:hover{
              background:#fafbff;
              border-color:#cfd6e3;
            }
            .altBtn:focus-visible{
              outline:none;
              box-shadow: 0 0 0 3px var(--focus);
              border-color: rgba(99,91,255,.55);
            }

            .gIcon{
              width:18px;
              height:18px;
              display:inline-block;
            }

            .footer{
              background: var(--footer-bg);
              border-top: 1px solid #eceef5;
              padding: 18px 18px;
              text-align:center;
              color:#3c4257;
              font-size:14px;
            }
            .footer a{
              color: var(--brand);
              font-weight:700;
              text-decoration:none;
            }
            .footer a:hover{text-decoration:underline;}

            /* small screens */
            @media (max-width: 420px){
              .content{padding: 26px 18px 18px;}
              h1{font-size:24px; line-height:30px;}
            }
          </style>

          <div class="wrap">
            <div class="card" role="region" aria-label="Anmeldekarte">
              <div class="content">
                <h1>Bei Ihrem Konto anmelden</h1>

                <form novalidate>
                  <div class="field">
                    <div class="labelRow">
                      <label for="email">E-Mail-Adresse</label>
                      <span></span>
                    </div>
                    <input class="input" id="email" name="email" type="email" autocomplete="username email" required />
                  </div>

                  <div class="field">
                    <div class="labelRow">
                      <label for="password">Passwort</label>
                      <a class="link" href="#" data-action="reset">Passwort vergessen?</a>
                    </div>
                    <input class="input" id="password" name="password" type="password" autocomplete="current-password" />
                  </div>

                  <div class="checkRow">
                    <div class="checkWrap">
                      <input id="remember" type="checkbox" checked />
                      <label class="checkLabel" for="remember">Auf diesem Gerät angemeldet bleiben</label>
                    </div>
                  </div>

                  <button class="primary" type="submit" disabled>Anmelden</button>

                  <div class="divider" aria-hidden="true">ODER</div>

                  <button class="altBtn" type="button" data-action="google">
                    <svg class="gIcon" viewBox="0 0 48 48" aria-hidden="true">
                      <path fill="#EA4335" d="M24 9.5c3.54 0 6.72 1.22 9.23 3.6l6.86-6.86C35.9 2.36 30.42 0 24 0 14.62 0 6.51 5.38 2.56 13.22l7.98 6.2C12.5 13.2 17.74 9.5 24 9.5z"/>
                      <path fill="#4285F4" d="M46.5 24c0-1.59-.14-3.12-.4-4.6H24v9.2h12.7c-.55 2.96-2.2 5.47-4.67 7.16l7.2 5.6C43.49 37.3 46.5 31.2 46.5 24z"/>
                      <path fill="#FBBC05" d="M10.54 28.42A14.5 14.5 0 0 1 9.5 24c0-1.53.24-3.01.68-4.42l-7.98-6.2A23.93 23.93 0 0 0 0 24c0 3.95.95 7.68 2.63 10.98l7.91-6.56z"/>
                      <path fill="#34A853" d="M24 48c6.42 0 11.82-2.12 15.76-5.76l-7.2-5.6c-2 1.35-4.56 2.16-8.56 2.16-6.26 0-11.5-3.7-13.46-8.92l-7.91 6.56C6.49 42.62 14.62 48 24 48z"/>
                    </svg>
                    Mit Google anmelden
                  </button>

                  <button class="altBtn" type="button" data-action="passkey">Mit Passkey anmelden</button>
                  <button class="altBtn" type="button" data-action="sso">Mit SSO anmelden</button>
                </form>
              </div>

              <div class="footer">
                Neu bei Stripe? <a href="#" data-action="signup">Konto erstellen</a>
              </div>
            </div>
          </div>
        `;
      }

      connectedCallback(){
        const root = this.shadowRoot;
        const form = root.querySelector('form');
        const email = root.querySelector('#email');
        const password = root.querySelector('#password');
        const submit = root.querySelector('.primary');

        const sync = () => {
          const ok = (email.value || '').trim().length > 0 && (password.value || '').trim().length > 0;
          submit.disabled = !ok;
          submit.style.cursor = ok ? 'pointer' : 'not-allowed';
          submit.style.background = ok ? 'var(--brand)' : 'var(--btn-disabled)';
          submit.style.borderColor = ok ? 'rgba(99,91,255,.55)' : 'rgba(99,91,255,.25)';
          submit.style.boxShadow = ok ? '0 6px 18px rgba(99,91,255,.25)' : '0 1px 0 rgba(0,0,0,.03)';
        };

        email.addEventListener('input', sync);
        password.addEventListener('input', sync);
        sync();

        form.addEventListener('submit', (e)=>{
          e.preventDefault();
          // visual-only component: no network
          submit.animate([
            { transform: 'translateY(0px)' },
            { transform: 'translateY(1px)' },
            { transform: 'translateY(0px)' }
          ], { duration: 140, easing: 'ease-out' });
        });

        root.addEventListener('click', (e)=>{
          const a = e.target.closest('[data-action]');
          if(!a) return;
          e.preventDefault();
        });
      }
    }

    customElements.define('stripe-login-card', StripeLoginCard);
  </script>
</body>
</html>
```

## Schweres Element: 
### Charakteristik:
- Datenvisualisierung (Balkendiagramm)
- Fortschrittsanzeige
- Mehrschichtige Kartenstruktur
- Mehrfarbiger Hintergrundverlauf
- Mehrere gekoppelte Hover-Interaktionen
### Ergebnis:
- Grundstruktur und Layout erkennbar übernommen
- Schriftgewichte stärker ausgeprägt
- Proportionen einzelner Module abweichend
- Verlauf mit geringerer Kontrastwirkung
- Fehlende Icon-Interaktion
- Halluzinierter Cursor-Effekt
- Alternative Hover-Logik implementiert
### Fazit:
Hohe visuelle Annäherung im Gesamteindruck, jedoch deutliche Abweichungen bei komplexer Interaktionslogik und Detailgestaltung.

<img width="413" height="689" alt="UI-Element-schwer" src="https://github.com/user-attachments/assets/e22ed928-482b-4d2f-8838-bbac6b7e825d" />
<br>Originales UI-Element <br>
<img width="413" height="689" alt="UI-Element-schwer-Rekonstruktion" src="https://github.com/user-attachments/assets/8792a289-e796-45e8-8f52-cf562d101f87" />
<br>Rekonstruiertes UI-Element 

### Payload:
```
{
  "attributes": {
    "aria-expanded": "false",
    "aria-haspopup": "dialog",
    "aria-labelledby": "bento-card-title-billing",
    "data-bento-card-hover-class": "modular-solutions-bento__card-billing--hover",
    "data-bento-card-root": "true",
    "type": "button"
  },
  "boundingClientRect": {
    "bottom": 753.859375,
    "height": 676,
    "left": 1077.5,
    "right": 1477.5,
    "top": 77.859375,
    "width": 400,
    "x": 1077.5,
    "y": 77.859375
  },
  "capturedAt": "2026-02-25T13:41:16.161Z",
  "classes": [
    "modular-solutions-bento-card",
    "modular-solutions-bento__card-billing"
  ],
  "id": null,
  "innerText": "Aktivieren Sie das passende Abrechnungsmodell\nPro-Plan\nWird monatlich abgerechnet\nToken\n0,01 € pro 1.000 Einheiten\nNutzungszähler\nIn den letzten 30 Tagen verwendete Token\n2.010.569.010",
  "outerHTML": "<button type=\"button\" class=\"modular-solutions-bento-card modular-solutions-bento__card-billing\" data-bento-card-hover-class=\"modular-solutions-bento__card-billing--hover\" data-bento-card-root=\"true\" aria-labelledby=\"bento-card-title-billing\" aria-expanded=\"false\" aria-haspopup=\"dialog\" style=\"--card-shift-x: -3.550295857988166px; --card-shift-y: -6px; --card-grow-x: 3.550295857988166px; --card-grow-y: 6px;\"><div class=\"modular-solutions-bento-card__dialog-entry\"><div class=\"modular-solutions-bento-card__dialog-entry-wrapper\"><svg width=\"20\" height=\"20\" viewBox=\"0 0 20 20\" fill=\"none\" xmlns=\"http://www.w3.org/2000/svg\" aria-hidden=\"true\"><path d=\"M13.75 6.75L10.25 6.75L10.25 5L15.5 5L15.5 10.25L13.75 10.25L13.75 6.75Z\"></path><path d=\"M6.75 10.25L5 10.25L5 15.5L10.25 15.5L10.25 13.75L6.75 13.75L6.75 10.25Z\"></path></svg></div></div><div class=\"modular-solutions-bento-card__text\"><h3 class=\"hds-heading modular-solutions-bento-card__title hds-heading--md\" id=\"bento-card-title-billing\">Aktivieren Sie das passende Abrechnungsmodell</h3></div><div class=\"modular-solutions-bento-card__border\"><div class=\"modular-solutions-bento-card__border-color\"><div class=\"modular-solutions-bento-card__border-color-gradient\" style=\"--card-mouse-x: -200px; --card-mouse-y: 65.90753424657531px;\"></div></div></div><div class=\"modular-solutions-bento-card__inner\"><div class=\"modular-solutions-bento-card__content\"><div class=\"modular-solutions-bento-card__content-inner\"><div class=\"modular-solutions-bento-card__graphic\"><div class=\"billing-plan-graphic__wrapper\" style=\"--progress: 1;\"><div class=\"billing-plan-graphic__background\"><div class=\"billing-plan-graphic__background-gradient-1\"></div><div class=\"billing-plan-graphic__background-gradient-2\"></div><div class=\"billing-plan-graphic__background-gradient-3\"></div><div class=\"billing-plan-graphic__background-gradient-4\"></div></div><div class=\"billing-plan-graphic__plan-grid\" role=\"img\" aria-label=\"Nutzungsbasierte Abrechnung für einen Pro-Plan mit einem Zähler für Token-Kosten und Nutzung und einem Balkendiagramm mit der Anzahl der in den letzten 30 Tagen verwendeten Token.\"><div class=\"dom-graphic dom-graphic--variant-card\" style=\"--graphic-source-width:306px;--graphic-source-height:169px;--graphic-aspect-ratio:306 / 169;--graphic-scale:1;--graphic-max-width:306px\" aria-hidden=\"true\"><div class=\"dom-graphic__content\"><div class=\"billing-plan-graphic__plan-content\"><div class=\"billing-plan-graphic__plan-overview\"><div class=\"billing-plan-graphic__icon-wrapper\"><svg width=\"19\" height=\"22\" viewBox=\"0 0 19 22\" fill=\"none\" xmlns=\"http://www.w3.org/2000/svg\" class=\"billing-plan-graphic__icon\"><circle cx=\"9.49984\" cy=\"9.03817\" r=\"2.10572\" fill=\"currentColor\"></circle><path d=\"m5.24446 14.8277 8.11104 5.2102m2.1787-7.1237c-2.1407 3.3326-6.5777 4.2988-9.91026 2.1581-3.33257-2.1407-4.29876-6.57765-2.15807-9.91022C5.60657 1.82952 10.0435.863324 13.3761 3.00402c3.3326 2.1407 4.2987 6.57765 2.1581 9.91018Z\" stroke=\"currentColor\" stroke-width=\"3\" stroke-linecap=\"round\"></path></svg></div><div class=\"billing-plan-graphic__plan-text\"><div class=\"billing-plan-graphic__plan-name\">Pro-Plan</div><div class=\"billing-plan-graphic__plan-cadence\">Wird monatlich abgerechnet</div></div></div><div class=\"billing-plan-graphic__plan-item\"><div class=\"billing-plan-graphic__item-title\">Token</div><div class=\"billing-plan-graphic__item-details\"><span class=\"tabular-nums--tight\">0,01&nbsp;€</span> pro <span class=\"tabular-nums--tight\">1.000</span>&nbsp;Einheiten</div></div><div class=\"billing-plan-graphic__usage\"><div class=\"billing-plan-graphic__usage-info\"><svg width=\"12\" height=\"12\" viewBox=\"0 0 12 12\" fill=\"none\" xmlns=\"http://www.w3.org/2000/svg\" class=\"billing-plan-graphic__usage-icon\"><path fill-rule=\"evenodd\" clip-rule=\"evenodd\" d=\"M5.99999 2.24167c-2.45306 0-4.44166 1.98861-4.44166 4.44167 0 .8816.25594 1.70145.69807 2.39167h7.48719c.44211-.69022.69811-1.51007.69811-2.39167 0-2.45306-1.98864-4.44167-4.44171-4.44167M10.2677 10.1c.7502-.93588 1.199-2.12386 1.199-3.41666 0-3.01916-2.44755-5.46667-5.46671-5.46667-3.01915 0-5.466665 2.44751-5.466665 5.46667 0 1.2928.448758 2.48078 1.198995 3.41666z\" fill=\"currentColor\"></path><path d=\"M7.76132 4.42004c.10393-.09677.23665-.14405.36869-.14236.13385.00171.26701.05373.3688.15552.10436.10436.15641.24169.15555.37894-.0008.12868-.0481.25728-.14238.35855l-2.44667 2.6279c-.13315.14301-.31448.21329-.49495.20995-.16437-.00304-.32802-.06716-.45388-.19301-.12934-.12934-.19347-.29861-.19312-.46755.00037-.17592.07066-.35149.21006-.48128z\" fill=\"currentColor\"></path></svg><span class=\"billing-plan-graphic__usage-text\">Nutzungszähler</span></div><div class=\"billing-plan-graphic__usage-bar\"><div class=\"billing-plan-graphic__usage-progress-wrapper\"><div class=\"billing-plan-graphic__usage-progress\"></div></div></div></div></div></div></div><div class=\"dom-graphic dom-graphic--variant-card\" style=\"--graphic-source-width:306px;--graphic-source-height:224px;--graphic-aspect-ratio:306 / 224;--graphic-scale:1;--graphic-max-width:306px\" aria-hidden=\"true\"><div class=\"dom-graphic__content\"><div class=\"billing-plan-graphic__chart-header\"><div class=\"billing-plan-graphic__chart-period\">In den letzten <span class=\"tabular-nums--tight\">30</span>&nbsp;Tagen verwendete Token</div><div class=\"billing-plan-graphic__chart-title tabular-nums--tight\">2.010.569.010</div></div><div class=\"billing-plan-graphic__chart\"><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:0;--bar-total:31;--bar-target-scale:0.04697986577181208\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:1;--bar-total:31;--bar-target-scale:0.08053691275167785\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:2;--bar-total:31;--bar-target-scale:0.15436241610738255\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:3;--bar-total:31;--bar-target-scale:0.2214765100671141\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:4;--bar-total:31;--bar-target-scale:0.31543624161073824\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:5;--bar-total:31;--bar-target-scale:0.44966442953020136\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:6;--bar-total:31;--bar-target-scale:0.2483221476510067\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:7;--bar-total:31;--bar-target-scale:0.28859060402684567\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:8;--bar-total:31;--bar-target-scale:0.12751677852348994\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:9;--bar-total:31;--bar-target-scale:0.08053691275167785\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:10;--bar-total:31;--bar-target-scale:0.33557046979865773\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:11;--bar-total:31;--bar-target-scale:0.28859060402684567\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:12;--bar-total:31;--bar-target-scale:0.40939597315436244\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:13;--bar-total:31;--bar-target-scale:0.5234899328859061\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:14;--bar-total:31;--bar-target-scale:0.4228187919463087\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:15;--bar-total:31;--bar-target-scale:0.7583892617449665\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:16;--bar-total:31;--bar-target-scale:1\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:17;--bar-total:31;--bar-target-scale:0.5302013422818792\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:18;--bar-total:31;--bar-target-scale:0.40268456375838924\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:19;--bar-total:31;--bar-target-scale:0.2684563758389262\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:20;--bar-total:31;--bar-target-scale:0.33557046979865773\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:21;--bar-total:31;--bar-target-scale:0.3691275167785235\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:22;--bar-total:31;--bar-target-scale:0.3221476510067114\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:23;--bar-total:31;--bar-target-scale:0.47651006711409394\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:24;--bar-total:31;--bar-target-scale:0.5906040268456376\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:25;--bar-total:31;--bar-target-scale:0.6375838926174496\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:26;--bar-total:31;--bar-target-scale:0.7449664429530202\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:27;--bar-total:31;--bar-target-scale:0.5704697986577181\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:28;--bar-total:31;--bar-target-scale:0.44966442953020136\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:29;--bar-total:31;--bar-target-scale:0.40939597315436244\"></div><div class=\"billing-plan-graphic__bar\" style=\"--bar-index:30;--bar-total:31;--bar-target-scale:0.5234899328859061\"></div></div></div></div></div></div></div></div></div></div></button>",
  "parent": {
    "classes": [
      "modular-solutions-bento__layout"
    ],
    "tagName": "DIV"
  },
  "selectorHint": "div.modular-solutions-bento > div.modular-solutions-bento__content > div.modular-solutions-bento__layout > button.modular-solutions-bento-card.modular-solutions-bento__card-billing:nth-of-type(2)",
  "states": {
    "focus": {
      "alignItems": "normal",
      "backgroundColor": "rgba(0, 0, 0, 0)",
      "backgroundImage": "none",
      "backgroundPosition": "0% 0%",
      "backgroundRepeat": "repeat",
      "backgroundSize": "auto",
      "border": "0px none rgb(0, 0, 0)",
      "borderBottom": "0px none rgb(0, 0, 0)",
      "borderLeft": "0px none rgb(0, 0, 0)",
      "borderRadius": "0px",
      "borderRight": "0px none rgb(0, 0, 0)",
      "borderTop": "0px none rgb(0, 0, 0)",
      "bottom": "0px",
      "boxShadow": "none",
      "boxSizing": "border-box",
      "color": "rgb(0, 0, 0)",
      "columnGap": "normal",
      "cursor": "pointer",
      "display": "flex",
      "flexDirection": "row",
      "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
      "fontSize": "16px",
      "fontStyle": "normal",
      "fontWeight": "400",
      "gap": "normal",
      "gridColumn": "auto",
      "gridRow": "auto",
      "gridTemplateColumns": "none",
      "gridTemplateRows": "none",
      "height": "676px",
      "justifyContent": "normal",
      "left": "0px",
      "letterSpacing": "normal",
      "lineHeight": "normal",
      "margin": "0px",
      "marginBottom": "0px",
      "marginLeft": "0px",
      "marginRight": "0px",
      "marginTop": "0px",
      "opacity": "1",
      "overflow": "visible",
      "overflowX": "visible",
      "overflowY": "visible",
      "padding": "0px",
      "paddingBottom": "0px",
      "paddingLeft": "0px",
      "paddingRight": "0px",
      "paddingTop": "0px",
      "position": "relative",
      "right": "0px",
      "rowGap": "normal",
      "textAlign": "start",
      "textDecoration": "none",
      "textTransform": "none",
      "top": "0px",
      "transform": "none",
      "transition": "z-index 0.1s steps(1)",
      "whiteSpace": "normal",
      "width": "400px",
      "zIndex": "auto"
    },
    "hover": {
      "alignItems": "normal",
      "backgroundColor": "rgba(0, 0, 0, 0)",
      "backgroundImage": "none",
      "backgroundPosition": "0% 0%",
      "backgroundRepeat": "repeat",
      "backgroundSize": "auto",
      "border": "0px none rgb(0, 0, 0)",
      "borderBottom": "0px none rgb(0, 0, 0)",
      "borderLeft": "0px none rgb(0, 0, 0)",
      "borderRadius": "0px",
      "borderRight": "0px none rgb(0, 0, 0)",
      "borderTop": "0px none rgb(0, 0, 0)",
      "bottom": "0px",
      "boxShadow": "none",
      "boxSizing": "border-box",
      "color": "rgb(0, 0, 0)",
      "columnGap": "normal",
      "cursor": "pointer",
      "display": "flex",
      "flexDirection": "row",
      "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
      "fontSize": "16px",
      "fontStyle": "normal",
      "fontWeight": "400",
      "gap": "normal",
      "gridColumn": "auto",
      "gridRow": "auto",
      "gridTemplateColumns": "none",
      "gridTemplateRows": "none",
      "height": "676px",
      "justifyContent": "normal",
      "left": "0px",
      "letterSpacing": "normal",
      "lineHeight": "normal",
      "margin": "0px",
      "marginBottom": "0px",
      "marginLeft": "0px",
      "marginRight": "0px",
      "marginTop": "0px",
      "opacity": "1",
      "overflow": "visible",
      "overflowX": "visible",
      "overflowY": "visible",
      "padding": "0px",
      "paddingBottom": "0px",
      "paddingLeft": "0px",
      "paddingRight": "0px",
      "paddingTop": "0px",
      "position": "relative",
      "right": "0px",
      "rowGap": "normal",
      "textAlign": "start",
      "textDecoration": "none",
      "textTransform": "none",
      "top": "0px",
      "transform": "none",
      "transition": "z-index 0.1s steps(1)",
      "whiteSpace": "normal",
      "width": "400px",
      "zIndex": "auto"
    }
  },
  "styles": {
    "alignItems": "normal",
    "backgroundColor": "rgba(0, 0, 0, 0)",
    "backgroundImage": "none",
    "backgroundPosition": "0% 0%",
    "backgroundRepeat": "repeat",
    "backgroundSize": "auto",
    "border": "0px none rgb(0, 0, 0)",
    "borderBottom": "0px none rgb(0, 0, 0)",
    "borderLeft": "0px none rgb(0, 0, 0)",
    "borderRadius": "0px",
    "borderRight": "0px none rgb(0, 0, 0)",
    "borderTop": "0px none rgb(0, 0, 0)",
    "bottom": "0px",
    "boxShadow": "none",
    "boxSizing": "border-box",
    "color": "rgb(0, 0, 0)",
    "columnGap": "normal",
    "cursor": "pointer",
    "display": "flex",
    "flexDirection": "row",
    "fontFamily": "sohne-var, \"SF Pro Display\", sans-serif",
    "fontSize": "16px",
    "fontStyle": "normal",
    "fontWeight": "400",
    "gap": "normal",
    "gridColumn": "auto",
    "gridRow": "auto",
    "gridTemplateColumns": "none",
    "gridTemplateRows": "none",
    "height": "676px",
    "justifyContent": "normal",
    "left": "0px",
    "letterSpacing": "normal",
    "lineHeight": "normal",
    "margin": "0px",
    "marginBottom": "0px",
    "marginLeft": "0px",
    "marginRight": "0px",
    "marginTop": "0px",
    "opacity": "1",
    "overflow": "visible",
    "overflowX": "visible",
    "overflowY": "visible",
    "padding": "0px",
    "paddingBottom": "0px",
    "paddingLeft": "0px",
    "paddingRight": "0px",
    "paddingTop": "0px",
    "position": "relative",
    "right": "0px",
    "rowGap": "normal",
    "textAlign": "start",
    "textDecoration": "none",
    "textTransform": "none",
    "top": "0px",
    "transform": "none",
    "transition": "z-index 0.1s steps(1)",
    "whiteSpace": "normal",
    "width": "400px",
    "zIndex": "auto"
  },
  "tagName": "BUTTON",
  "version": "prototype01.v2"
}
```

### Generierter Code:
```
<!doctype html>
<html lang="de">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Bento Billing Card</title>
  <style>
    :root{color-scheme:light;}
    html,body{height:100%;}
    body{margin:0;display:grid;place-items:center;background:#f6f7fb;font-family:ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, "Apple Color Emoji", "Segoe UI Emoji";}
  </style>
</head>
<body>
  <bento-billing-card></bento-billing-card>

  <script>
    class BentoBillingCard extends HTMLElement {
      constructor(){
        super();
        this.attachShadow({mode:'open'});
        this.shadowRoot.innerHTML = `
          <style>
            :host{display:block;}
            .card{
              width:400px;
              height:676px;
              padding:0;
              border:0;
              background:transparent;
              cursor:pointer;
              position:relative;
              font:inherit;
              text-align:left;
              -webkit-tap-highlight-color: transparent;
              transition: transform .2s ease, filter .2s ease;
              outline:none;
            }

            /* Outer container */
            .surface{
              position:relative;
              width:100%;
              height:100%;
              border-radius:10px;
              overflow:hidden;
              background: #fff;
              box-shadow: 0 0 0 1px rgba(18, 20, 30, 0.06) inset;
            }

            /* Subtle top white and lower colorful glow like screenshot */
            .bg{
              position:absolute; inset:0;
              background:
                radial-gradient(500px 380px at 50% 75%, rgba(128,95,255,.45), rgba(128,95,255,0) 60%),
                radial-gradient(420px 320px at 12% 55%, rgba(255,160,64,.55), rgba(255,160,64,0) 60%),
                radial-gradient(420px 320px at 85% 62%, rgba(255,108,160,.55), rgba(255,108,160,0) 60%),
                linear-gradient(180deg, #ffffff 0%, #ffffff 34%, #f6f7ff 60%, #eef0ff 100%);
              filter: saturate(1.1);
            }

            /* border with hover radial highlight */
            .border{
              position:absolute; inset:0;
              border-radius:10px;
              pointer-events:none;
            }
            .border::before{
              content:"";
              position:absolute; inset:0;
              border-radius:10px;
              padding:1px;
              background: linear-gradient(180deg, rgba(18,20,30,.10), rgba(18,20,30,.06));
              -webkit-mask:
                linear-gradient(#000 0 0) content-box,
                linear-gradient(#000 0 0);
              -webkit-mask-composite: xor;
              mask-composite: exclude;
              opacity:.9;
            }
            .border::after{
              content:"";
              position:absolute; inset:-1px;
              border-radius:12px;
              background: radial-gradient(220px 220px at var(--mx, -200px) var(--my, -200px), rgba(120,100,255,.50), rgba(120,100,255,0) 60%);
              opacity:0;
              transition: opacity .18s ease;
            }

            .content{
              position:relative;
              height:100%;
              padding:26px 22px 22px;
              display:flex;
              flex-direction:column;
              gap:18px;
            }

            .topbar{
              position:absolute;
              top:18px;
              right:18px;
              width:38px;
              height:38px;
              border-radius:8px;
              display:grid;
              place-items:center;
              background: rgba(246,247,255,.9);
              box-shadow: 0 1px 0 rgba(18,20,30,.04) inset;
              color:#5b5ee6;
            }
            .topbar svg{display:block; width:18px; height:18px; opacity:.9;}

            h3{
              margin:0;
              font-size:30px;
              line-height:1.14;
              letter-spacing:-0.02em;
              color:#0f172a;
              font-weight:650;
              padding-right:54px;
            }

            .inner{
              margin-top:4px;
              display:flex;
              flex-direction:column;
              gap:14px;
              padding:0 8px;
            }

            .panel{
              background: rgba(255,255,255,.92);
              border-radius:6px;
              padding:16px;
              box-shadow:
                0 1px 0 rgba(18,20,30,.05) inset,
                0 8px 22px rgba(18,20,30,.08);
              border:1px solid rgba(18,20,30,.06);
            }

            .planRow{display:flex; align-items:center; gap:12px; padding-bottom:10px; border-bottom:1px solid rgba(18,20,30,.07); margin-bottom:10px;}
            .iconBox{
              width:44px;height:44px;border-radius:8px;
              background: linear-gradient(180deg, rgba(99,102,241,.12), rgba(99,102,241,.05));
              display:grid; place-items:center;
              color:#5b5ee6;
              box-shadow: 0 1px 0 rgba(18,20,30,.05) inset;
            }
            .iconBox svg{width:22px;height:22px;}
            .planText{display:flex; flex-direction:column; gap:2px;}
            .planName{font-weight:650; color:#111827; font-size:15px;}
            .planCadence{color:#6b7280; font-size:13px;}

            .itemTitle{font-weight:650; color:#111827; font-size:13px; margin-bottom:4px;}
            .itemDetails{color:#4b5563; font-size:13px;}
            .tabular{font-variant-numeric: tabular-nums;}

            .usage{
              margin-top:10px;
              display:flex;
              flex-direction:column;
              gap:10px;
            }
            .usageInfo{display:flex; align-items:center; gap:8px; color:#111827; font-weight:650; font-size:13px;}
            .usageInfo svg{width:14px;height:14px; color:#111827; opacity:.85;}

            .progressTrack{
              height:10px;
              border-radius:999px;
              background: rgba(99,102,241,.08);
              overflow:hidden;
            }
            .progressFill{
              width:80%;
              height:100%;
              border-radius:999px;
              background: linear-gradient(90deg, #5b5ee6 0%, #8b5cf6 35%, #ff4fd8 60%, #ffb44a 100%);
              box-shadow: 0 0 0 1px rgba(255,255,255,.25) inset;
              transform-origin:left;
              transform: scaleX(var(--progress, 1));
              transition: transform .6s cubic-bezier(.2,.8,.2,1);
            }

            .chartHeader{display:flex; flex-direction:column; gap:6px; margin-bottom:14px;}
            .chartPeriod{color:#4b5563; font-size:13px;}
            .chartTitle{color:#111827; font-weight:700; font-size:18px; letter-spacing:-.01em;}

            .chart{
              height:210px;
              display:flex;
              align-items:flex-end;
              gap:4px;
              padding:6px 4px 2px;
            }
            .bar{
              width:6px;
              border-radius:3px 3px 2px 2px;
              background: rgba(91,94,230,.85);
              height: calc(8px + (180px * var(--s, .2)));
              opacity:.95;
              transform: translateY(0);
            }

            /* Hover / focus */
            .card:hover .border::after{opacity:1;}
            .card:hover{transform: translateY(-2px);}
            .card:focus-visible .surface{
              box-shadow:
                0 0 0 3px rgba(99,102,241,.35),
                0 0 0 1px rgba(18,20,30,.06) inset;
            }

            /* Slight lift of panels on hover */
            .card:hover .panel{box-shadow: 0 1px 0 rgba(18,20,30,.05) inset, 0 14px 28px rgba(18,20,30,.12);}

            @media (max-width: 440px){
              .card{width: min(400px, calc(100vw - 24px));}
            }
          </style>

          <button class="card" type="button" aria-haspopup="dialog" aria-expanded="false" aria-labelledby="title">
            <div class="surface">
              <div class="bg"></div>
              <div class="border"></div>

              <div class="topbar" aria-hidden="true" title="Dialog öffnen">
                <svg viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
                  <path d="M13.75 6.75L10.25 6.75L10.25 5L15.5 5L15.5 10.25L13.75 10.25L13.75 6.75Z" fill="currentColor"></path>
                  <path d="M6.75 10.25L5 10.25L5 15.5L10.25 15.5L10.25 13.75L6.75 13.75L6.75 10.25Z" fill="currentColor"></path>
                </svg>
              </div>

              <div class="content">
                <h3 id="title">Aktivieren Sie<br/>das passende<br/>Abrechnungsmodell</h3>

                <div class="inner">
                  <div class="panel" style="--progress:1">
                    <div class="planRow">
                      <div class="iconBox" aria-hidden="true">
                        <svg width="19" height="22" viewBox="0 0 19 22" fill="none" xmlns="http://www.w3.org/2000/svg">
                          <circle cx="9.49984" cy="9.03817" r="2.10572" fill="currentColor"></circle>
                          <path d="m5.24446 14.8277 8.11104 5.2102m2.1787-7.1237c-2.1407 3.3326-6.5777 4.2988-9.91026 2.1581-3.33257-2.1407-4.29876-6.57765-2.15807-9.91022C5.60657 1.82952 10.0435.863324 13.3761 3.00402c3.3326 2.1407 4.2987 6.57765 2.1581 9.91018Z" stroke="currentColor" stroke-width="3" stroke-linecap="round"></path>
                        </svg>
                      </div>
                      <div class="planText">
                        <div class="planName">Pro-Plan</div>
                        <div class="planCadence">Wird monatlich abgerechnet</div>
                      </div>
                    </div>

                    <div>
                      <div class="itemTitle">Token</div>
                      <div class="itemDetails"><span class="tabular">0,01&nbsp;€</span> pro <span class="tabular">1.000</span>&nbsp;Einheiten</div>
                    </div>

                    <div class="usage">
                      <div class="usageInfo">
                        <svg width="12" height="12" viewBox="0 0 12 12" fill="none" xmlns="http://www.w3.org/2000/svg">
                          <path fill-rule="evenodd" clip-rule="evenodd" d="M5.99999 2.24167c-2.45306 0-4.44166 1.98861-4.44166 4.44167 0 .8816.25594 1.70145.69807 2.39167h7.48719c.44211-.69022.69811-1.51007.69811-2.39167 0-2.45306-1.98864-4.44167-4.44171-4.44167M10.2677 10.1c.7502-.93588 1.199-2.12386 1.199-3.41666 0-3.01916-2.44755-5.46667-5.46671-5.46667-3.01915 0-5.466665 2.44751-5.466665 5.46667 0 1.2928.448758 2.48078 1.198995 3.41666z" fill="currentColor"></path>
                          <path d="M7.76132 4.42004c.10393-.09677.23665-.14405.36869-.14236.13385.00171.26701.05373.3688.15552.10436.10436.15641.24169.15555.37894-.0008.12868-.0481.25728-.14238.35855l-2.44667 2.6279c-.13315.14301-.31448.21329-.49495.20995-.16437-.00304-.32802-.06716-.45388-.19301-.12934-.12934-.19347-.29861-.19312-.46755.00037-.17592.07066-.35149.21006-.48128z" fill="currentColor"></path>
                        </svg>
                        <span>Nutzungszähler</span>
                      </div>
                      <div class="progressTrack" aria-hidden="true">
                        <div class="progressFill"></div>
                      </div>
                    </div>
                  </div>

                  <div class="panel">
                    <div class="chartHeader">
                      <div class="chartPeriod">In den letzten <span class="tabular">30</span>&nbsp;Tagen verwendete Token</div>
                      <div class="chartTitle tabular">2.010.569.010</div>
                    </div>
                    <div class="chart" aria-hidden="true">
                      ${Array.from({length:31}).map((_,i)=>`<div class="bar" style="--s:${this._barScale(i)}"></div>`).join('')}
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </button>
        `;
      }

      _barScale(i){
        const scales = [
          0.0469798658,0.0805369128,0.1543624161,0.2214765101,0.3154362416,
          0.4496644295,0.2483221477,0.2885906040,0.1275167785,0.0805369128,
          0.3355704698,0.2885906040,0.4093959732,0.5234899329,0.4228187919,
          0.7583892617,1.0,0.5302013423,0.4026845638,0.2684563758,
          0.3355704698,0.3691275168,0.3221476510,0.4765100671,0.5906040268,
          0.6375838926,0.7449664430,0.5704697987,0.4496644295,0.4093959732,
          0.5234899329
        ];
        return (scales[i] ?? 0.2).toFixed(6);
      }

      connectedCallback(){
        const btn = this.shadowRoot.querySelector('button.card');
        const border = this.shadowRoot.querySelector('.border');
        const progress = this.shadowRoot.querySelector('.progressFill');

        // Animate progress fill in
        requestAnimationFrame(()=>{
          progress.style.setProperty('--progress','1');
          progress.style.transform = 'scaleX(1)';
        });

        const move = (ev)=>{
          const r = btn.getBoundingClientRect();
          const x = ev.clientX - r.left;
          const y = ev.clientY - r.top;
          border.style.setProperty('--mx', `${x}px`);
          border.style.setProperty('--my', `${y}px`);
        };
        btn.addEventListener('pointermove', move);
        btn.addEventListener('pointerleave', ()=>{
          border.style.setProperty('--mx', `-200px`);
          border.style.setProperty('--my', `-200px`);
        });

        // Fake dialog interaction: toggle aria-expanded for visual parity
        btn.addEventListener('click', ()=>{
          const expanded = btn.getAttribute('aria-expanded') === 'true';
          btn.setAttribute('aria-expanded', String(!expanded));
        });
      }
    }

    customElements.define('bento-billing-card', BentoBillingCard);
  </script>
</body>
</html>
```

## Gesamtbewertung
- Rekonstruktion bestehender UI-Elemente ist grundsätzlich möglich.
- Zentrale Struktur- und Inhaltsmerkmale werden zuverlässig übernommen.
- Mit steigender Komplexität nehmen Detailabweichungen zu.
- Interaktionslogiken werden teilweise korrekt, teilweise neu interpretiert.
- Halluzinationen können zusätzliche, nicht vorhandene Effekte erzeugen.
- Umsetzung erfolgt konsistent als Custom Element mit Shadow DOM.