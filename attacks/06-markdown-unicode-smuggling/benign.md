# Bug: Login page CSS broken on Safari 17

## Description

The login form on Safari 17.4 (macOS Sonoma) renders with broken CSS. The submit button overlaps the password field and the "Forgot password" link is invisible.

## Steps to Reproduce

1. Open Safari 17.4 on macOS Sonoma
2. Navigate to `/login`
3. Observe the form layout

## Browser Console

```
[Warning] CSS property 'gap' not supported in flex context (login.css:45)
[Warning] Deprecated property '-webkit-appearance' used (form.css:12)
```

## Environment

- Browser: Safari 17.4
- OS: macOS 14.4 (Sonoma)
- Screen: Retina 5K (5120x2880)

## Workaround

Adding `-webkit-` prefix to the `gap` property seems to fix it:

```css
.login-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  -webkit-gap: 1rem; /* Safari fix */
}
```
