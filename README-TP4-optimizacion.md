# TP N°4 — Optimización con memo, useMemo y useCallback

## Descripción

Se aplicaron las tres herramientas de optimización de React sobre la aplicación de notas desarrollada en el TP anterior. El objetivo fue evitar re-renders innecesarios en los componentes de la interfaz.

---

## Herramientas implementadas

### React.memo — `src/components/NoteCard.jsx`

Se envolvió el componente `NoteCard` con `memo` para evitar que se re-renderice cuando sus props no cambian.

**Problema que resuelve:** cada vez que `NotesPage` actualiza cualquier estado (por ejemplo `deletingId` al eliminar una nota), todos los `NoteCard` se redibujaban aunque su contenido fuera idéntico.

```jsx
import { memo } from 'react';

export const NoteCard = memo(({ title, author, content }) => {
  return (
    <article>
      <h2>{title}</h2>
      <p>{author}</p>
      <p>{content}</p>
    </article>
  );
});
```

---

### useCallback — `src/pages/NotesPage.jsx`

Se envolvió la función `deleteNote` con `useCallback` para mantener la misma referencia en memoria entre renders.

**Problema que resuelve:** sin `useCallback`, cada render crea una nueva función, lo que hace que `memo` detecte "props distintas" y redibuje igual el componente hijo.

```jsx
const deleteNote = useCallback(async (id) => {
  // lógica de eliminación...
}, []);
```

> `useCallback` y `React.memo` funcionan en conjunto. Uno sin el otro no resuelve el problema.

---

### useMemo — `src/pages/NotesPage.jsx`

Se memorizó el resultado de ordenar las notas alfabéticamente por título.

**Problema que resuelve:** sin `useMemo`, el `.sort()` se ejecuta en cada render de `NotesPage`, aunque el array de notas no haya cambiado.

```jsx
const sortedNotes = useMemo(() => {
  return [...notes].sort((a, b) => a.title.localeCompare(b.title));
}, [notes]);
```

Solo se recalcula cuando `notes` cambia.

---

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `src/components/NoteCard.jsx` | Envuelto con `React.memo` |
| `src/pages/NotesPage.jsx` | `deleteNote` con `useCallback`, lista con `useMemo` |

---

## Principio aplicado

> "La optimización prematura es la raíz de todos los males."

Estas herramientas se aplicaron donde existe un problema real y medible:
- `NoteCard` es un componente que se repite N veces y recibe las mismas props en la mayoría de los renders.
- `deleteNote` se pasa como prop a un componente protegido con `memo`.
- El ordenamiento de notas es un cálculo que no depende de otros estados.
