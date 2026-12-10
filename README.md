# Geometry Formula Face-Off

A browser-based Geometry formula team game using Firebase Realtime Database for shared classroom state.

## Publish with GitHub Pages
1. Upload `index.html` to the **root** of your GitHub repository (not inside a nested folder).
2. In GitHub, open **Settings → Pages**.
3. Set the source to **Deploy from a branch**, choose `main` and `/(root)`, then Save.

## Firebase setup required before use
1. In Firebase Console, open **Authentication → Sign-in method** and enable **Anonymous** sign-in.
2. In **Realtime Database → Rules**, replace the rules with the following and click Publish:

```json
{
  "rules": {
    "classroom": {
      ".read": "auth != null",
      ".write": "auth != null"
    }
  }
}
```

These are starter classroom rules: they require Firebase anonymous sign-in but allow any signed-in visitor to read/write the classroom game. Use only for a controlled classroom pilot; they are not a hardened public deployment. The teacher PIN is a convenience gate in the page, not secure authentication. Do not put private student information in the game.

## Notes
- The Firebase web configuration is included in `index.html` and is designed for client-side use.
- The Realtime Database path used is `/classroom/current`.
- The teacher PIN currently defaults to `2468`; change `TEACHER_PIN` in `index.html` before class.
- Use the same GitHub Pages URL on the teacher and student devices.
