[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 34 Reading: Login and Auth in React [src](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-34/DISCUSSION.html)
- These handle a few scenarios
  - Check user validity and whether they are signed in
  - What permissions does each user have
    - this can be checked with token contents and contact between UI and API

## `<Auth />`
- Pending permissions and login status, allows component or jsx access/visibility
- Don't use Redux because we don't want to force implementors into a specific state management system

```javascript
// The div only shows if you are logged in
  <Auth>
    <div />
  </Auth>

// The div only shows if you are logged in AND have read permissions
  <Auth capability="read">
    <div />
  </Auth>
```

## Additional Reading
- [rbac](https://digitalguardian.com/blog/what-role-based-access-control-rbac-examples-benefits-and-more)
- [react-cookies component](https://www.npmjs.com/package/react-cookies)
- [react-cookie library](https://www.npmjs.com/package/react-cookie)