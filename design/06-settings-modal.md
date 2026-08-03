# Settings Modal and Favorite Controls

## Goal

Move configuration out of the header into a roomy modal while keeping frequently used controls one click away.

## Behaviour

- The header always shows the microphone and settings buttons.
- The settings button opens a modal containing all configuration and secondary actions.
- Modal controls have room for useful names and descriptions.
- Changes apply immediately.
- Each modal control can be favorited or unfavorited.
- Favorited controls also appear in the header.
- Favorites are persisted locally and are not limited in number.
- Header controls always use one fixed order; users cannot reorder them.
- Reset frequency range is an action, but can still be favorited.
- On mobile, the modal provides a large, touch-friendly settings surface.

## Structure

- `App.vue` owns the settings, actions, favorites, and explicit header markup.
- A standalone modal component explicitly lays out every control and its description.
- Header buttons use `v-if` to show their favorite state in template order.
- Header and modal templates may repeat presentation markup so each can be designed independently.
- Both presentations operate on the same underlying state and actions.
- Do not define control presentation in a TypeScript list of metadata objects.

```vue
<button v-if="isFavorite('follow')" @click="follow = !follow">...</button>
<button v-if="isFavorite('spectrogram')" @click="showSpectrogram = !showSpectrogram">...</button>
<button @click="toggleMicrophone">...</button>
<button @click="settingsOpen = true">...</button>
```
