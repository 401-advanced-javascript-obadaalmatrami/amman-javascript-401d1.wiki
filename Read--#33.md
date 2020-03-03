Read
Authentication + Role-Based Authorization

<Auth /> component

Based on your permissions and login status, it either gives you access to a component or jsx or hides it.
Must not use Redux

Example :
// The div only shows if you are logged in
  <Auth>
    <div />
  </Auth>

// The div only shows if you are logged in AND have read permissions
  <Auth capability="read">
    <div />
  </Auth>
