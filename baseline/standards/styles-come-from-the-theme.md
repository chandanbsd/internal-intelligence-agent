# Colours, fonts and sizes come from the theme

## End result
Components take colours, fonts, text sizes and corners from the theme and never write their own. Angular Material is changed only through its supported settings, never through its inner classes, so an upgrade doesn't break our pages.

## Snippets
```scss
// yes
color: var(--mat-sys-on-surface-variant);
@include mat.button-overrides((filled-container-shape: 8px));   // only in the theme

// no
color: #4a525b;
.mat-mdc-button .mdc-button__label { letter-spacing: 0; }
```

## Checked by
Stylelint refuses literal colours, fonts, text sizes and corners, and Material's inner classes. It doesn't read styles inside TypeScript, so components keep them in `.scss` files.

## Exceptions
None.
