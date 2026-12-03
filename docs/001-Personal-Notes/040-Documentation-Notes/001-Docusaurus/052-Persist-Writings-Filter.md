---
title: "Persist Writings Filter"
sidebar_position: 52
description: "Keep the selected Writings category filter when returning from a post"
tags:
  - Docusaurus
---

## Overview

The Writings list page filters posts by category, such as Arts or Book Reviews. By default, the filter lives in React state, so it resets when the page unmounts.

Opening a post and clicking **Back to Writings** removes the filter. Saving the selection in `sessionStorage` keeps it until the user clears it.


## Where the Filter Lives

| File                                       | Purpose                                         |
| ------------------------------------------ | ----------------------------------------------- |
| `src/theme/BlogListPage/index.tsx`         | Holds the filter state and renders the list.    |
| `src/theme/BlogPostItem/Header/index.tsx`  | Renders the **Back to Writings** link.          |

The back link only navigates to `/writings`, so it needs no change. The list page handles saving and restoring.


## Save and Restore the Filter

Add a storage key and import `useEffect`:

```tsx
import React, {useEffect, useState} from 'react';

const FILTER_STORAGE_KEY = 'writings:selectedCategories';
```

Inside the component, restore the saved value after the page mounts:

```tsx
const [selectedCategories, setSelectedCategories] = useState<string[]>([]);
const [restored, setRestored] = useState(false);

useEffect(() => {
  try {
    const saved = JSON.parse(window.sessionStorage.getItem(FILTER_STORAGE_KEY) ?? '[]');
    const validIds = getCategories().map(({id}) => id);
    if (Array.isArray(saved)) {
      setSelectedCategories(saved.filter((id) => validIds.includes(id)));
    }
  } catch {
    // Storage unavailable or invalid; fall back to no filter.
  }
  setRestored(true);
}, []);
```

Then save the selection whenever it changes:

```tsx
useEffect(() => {
  if (!restored) return;
  try {
    window.sessionStorage.setItem(FILTER_STORAGE_KEY, JSON.stringify(selectedCategories));
  } catch {
    // Ignore storage errors.
  }
}, [selectedCategories, restored]);
```

Clicking the active category again or using Clear saves an empty array, so the filter only goes away when the user removes it.


## Why Restore in useEffect

Docusaurus renders pages on the server during the build, where `window` does not exist.

- Start with an empty filter so the server and browser render the same HTML.
- Restore the saved value after mount to avoid a hydration mismatch.
- Use the `restored` flag so the initial empty state never overwrites the saved value.

**Note**: The full list may flash for a moment before the saved filter is applied.


## sessionStorage or localStorage

| Storage          | Lifetime                               |
| ---------------- | -------------------------------------- |
| `sessionStorage` | Lasts for the current browser tab.     |
| `localStorage`   | Persists across visits and new tabs.   |

This setup uses `sessionStorage`. To keep the filter across visits, replace both `sessionStorage` calls with `localStorage`.


## Validation

Start the development server and test the flow:

```bash
npm start
```

- Select a category, such as Arts, on `/writings`.
- Open a post and click **Back to Writings**.
- Confirm the same category is still selected and the list stays filtered.
- Clear the filter, open a post, and go back to confirm the full list appears.
