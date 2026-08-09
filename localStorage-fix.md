# LocalStorage Fix for App.tsx

## Problem Identified

The localStorage is being cleared on page refresh because of the order of useEffect execution:

1. **Initial render**: `todos` state is initialized as empty array `[]`
2. **Second useEffect runs FIRST**: Saves the empty array to localStorage (overwrites existing data)
3. **First useEffect runs**: Tries to load data, but it's already been overwritten with `[]`

## Solution

Add a flag to prevent saving to localStorage on the initial mount. Only save after the data has been loaded.

## Changes Required in `src/App.tsx`

### 1. Add a new state to track if initial load is complete:

```typescript
const [isInitialLoad, setIsInitialLoad] = useState<boolean>(true);
```

### 2. Update the first useEffect (loading data):

```typescript
useEffect(() => {
  // Load todos from local storage on initial render
  const storedTodos = localStorage.getItem(LOCAL_STORAGE_KEY);
  if (storedTodos) {
    setTodos(JSON.parse(storedTodos));
  }
  setLoading(false);
  setIsInitialLoad(false); // Mark initial load as complete
}, []);
```

### 3. Update the second useEffect (saving data):

```typescript
useEffect(() => {
  // Save todos to local storage whenever the todos state changes
  // Skip saving on initial load to prevent overwriting existing data
  if (!isInitialLoad) {
    localStorage.setItem(LOCAL_STORAGE_KEY, JSON.stringify(todos));
  }
}, [todos, isInitialLoad]);
```

## Summary

- Added `isInitialLoad` state to track if the component has finished loading data
- Modified the save useEffect to skip saving until after initial load is complete
- This prevents the empty array from overwriting stored todos on page refresh

## Testing

After applying these changes:
1. Add some todos
2. Refresh the page
3. Todos should persist correctly
