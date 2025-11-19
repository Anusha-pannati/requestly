# Tab Drag-and-Drop Test Guide

This document describes how to test the drag-and-drop functionality for reordering API Client tabs.

## Implementation Summary

The following changes were made to implement drag-and-drop tab reordering:

### Files Modified:
1. **tabServiceStore.ts** - Added `reorderTabs` action to handle tab reordering logic
2. **TabsContainer.tsx** - Integrated DraggableTab component and wired up reorder functionality
3. **tabsContainer.scss** - Added transition animation for smoother drag experience

### Files Created:
1. **DraggableTab.tsx** - New component that wraps tab labels to make them draggable using react-dnd

## Features Implemented

1. ✅ **Drag-and-Drop Reordering**: Users can drag any tab and drop it in a new position
2. ✅ **Visual Feedback**: 
   - Dragging tab becomes semi-transparent (50% opacity)
   - Drop target shows highlighted background
3. ✅ **Session Persistence**: Tab order is automatically saved to localStorage via zustand persist middleware
4. ✅ **Cross-Session Persistence**: Tab order persists across browser sessions

## Manual Testing Steps

### Prerequisites
1. Build and run the application:
   ```bash
   cd /home/engine/project/app
   npm run start
   ```
2. Navigate to the API Client section
3. Open multiple tabs (Requests, Collections, Environments)

### Test Cases

#### Test 1: Basic Drag and Drop
1. Open at least 3 tabs in the API Client
2. Click and hold on any tab (except the last one)
3. Drag it to a different position
4. Release the mouse button
5. **Expected**: The tab should move to the new position

#### Test 2: Visual Feedback During Drag
1. Start dragging a tab
2. **Expected**: 
   - The dragged tab should become semi-transparent (50% opacity)
   - As you hover over other tabs, they should show a background highlight

#### Test 3: Tab Order Persistence Within Session
1. Reorder tabs by dragging and dropping
2. Open a new tab
3. Close a tab
4. **Expected**: The custom order of remaining tabs should be maintained

#### Test 4: Tab Order Persistence Across Sessions
1. Reorder tabs by dragging and dropping
2. Note the final order
3. Refresh the page (F5)
4. **Expected**: Tabs should reappear in the same order

#### Test 5: Close Tab After Reordering
1. Reorder tabs
2. Close the first tab
3. Close the last tab
4. Close a middle tab
5. **Expected**: Remaining tabs should maintain their relative order

#### Test 6: Tab Interactions Still Work
1. After reordering, verify that:
   - Clicking on tabs still switches between them
   - Close buttons (X) still work
   - Double-clicking preview tabs still works
   - Adding new tabs works correctly

#### Test 7: Cannot Drop on Same Position
1. Try to drag a tab and drop it on itself
2. **Expected**: Nothing should happen (no reordering)

#### Test 8: Multiple Reorders in Sequence
1. Open 4+ tabs
2. Reorder them multiple times in succession
3. **Expected**: Each reorder operation should work correctly

## Known Limitations

- Tab order is stored in localStorage, so it's per-browser/per-device
- If localStorage is cleared, tab order will reset

## Technical Details

### How It Works

1. **DraggableTab Component**: Wraps each tab label with drag-and-drop functionality using `useDrag` and `useDrop` hooks from react-dnd
2. **reorderTabs Action**: When a tab is dropped on a target, it:
   - Converts the tabs Map to an array
   - Removes the dragged tab from its current position
   - Inserts it at the target position
   - Creates a new Map with the reordered tabs
3. **Persistence**: The zustand persist middleware automatically saves the tabs Map to localStorage, including the order

### Browser Compatibility

This feature uses the HTML5 Drag and Drop API via react-dnd, which is supported in:
- Chrome/Edge: ✅
- Firefox: ✅
- Safari: ✅
- Opera: ✅

## Troubleshooting

### Issue: Tabs don't drag
**Solution**: Ensure DndProvider is properly set up in the API Client container (already implemented in container.tsx)

### Issue: Tab order resets on refresh
**Solution**: Check browser console for localStorage errors. The zustand persist middleware should be working.

### Issue: Drag looks broken or choppy
**Solution**: Check if react-dnd and react-dnd-html5-backend are properly installed:
```bash
npm list react-dnd react-dnd-html5-backend
```
