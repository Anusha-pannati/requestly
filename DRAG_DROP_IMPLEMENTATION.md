# Tab Drag-and-Drop Implementation

## Overview

This document describes the implementation of drag-and-drop functionality for reordering API Client tabs (Requests, Collections, Environments) in Requestly.

## Features

✅ **Drag-and-Drop Reordering**: Users can drag any tab and drop it in a new position to reorder  
✅ **Visual Feedback**: Dragged tabs show transparency, drop targets are highlighted  
✅ **Session Persistence**: Tab order is maintained during the current session  
✅ **Cross-Session Persistence**: Tab order is saved to localStorage and restored on page reload  

## Implementation Details

### Files Modified

1. **app/src/componentsV2/Tabs/store/tabServiceStore.ts**
   - Added `reorderTabs` action to the `TabActions` type
   - Implemented `reorderTabs` method that:
     - Takes `draggedTabId` and `targetTabId` as parameters
     - Finds indices of both tabs in the current order
     - Removes the dragged tab from its position
     - Finds the target's NEW index in the modified array (after removal)
     - Inserts the dragged tab at the target's position
     - Preserves the Map structure for persistence
     - **Note**: Updated to use simpler, more reliable logic that finds the target's new index after removal instead of calculating adjustments

2. **app/src/componentsV2/Tabs/components/TabsContainer.tsx**
   - Imported `DraggableTab` component
   - Added `reorderTabs` to the selector list from store
   - Wrapped tab labels with `DraggableTab` component
   - Added `reorderTabs` to the dependency array of the `tabItems` useMemo

3. **app/src/componentsV2/Tabs/components/tabsContainer.scss**
   - Added `transition: transform 0.2s ease;` for smoother drag animations

### Files Created

1. **app/src/componentsV2/Tabs/components/DraggableTab.tsx**
   - New component that makes tabs draggable using react-dnd
   - Uses `useDrag` hook to make the tab draggable
   - Uses `useDrop` hook to make the tab a drop target
   - Provides visual feedback during drag (opacity, background color)
   - Calls `onReorder` callback when a tab is dropped

## Technical Architecture

### Drag and Drop Flow

```
1. User clicks and drags a tab
   ↓
2. useDrag hook captures the drag event
   ↓
3. Visual feedback: tab opacity changes to 50%
   ↓
4. User hovers over another tab (drop target)
   ↓
5. useDrop hook highlights the drop target
   ↓
6. User releases mouse (drop event)
   ↓
7. DraggableTab calls onReorder(draggedTabId, targetTabId)
   ↓
8. reorderTabs action in store:
   - Converts tabs Map to array
   - Finds draggedIndex and targetIndex
   - Removes dragged tab from current position
   - Finds the target tab's NEW index in the modified array
   - Inserts dragged tab at the target's new position
   - Creates new Map with reordered tabs
   ↓
9. Store triggers re-render with new tab order
   ↓
10. Zustand persist middleware saves to localStorage
```

### Data Structure

The tabs are stored in a Map where:
- **Key**: `TabId` (number)
- **Value**: `TabStore` (Zustand store for tab state)

JavaScript Maps maintain insertion order, so reordering is achieved by:
1. Converting Map to array of entries: `Array.from(tabs.entries())`
2. Manipulating array order with splice operations
3. Creating new Map from reordered array: `new Map(reorderedArray)`

### Persistence

Tab order is automatically persisted using Zustand's persist middleware:
- **Storage**: localStorage
- **Key**: `rq_tabs_store`
- **Persisted Data**: Tab IDs, sources, and their order in the Map

## Usage

The drag-and-drop functionality is automatically available once the implementation is deployed. Users can:

1. Open multiple tabs in the API Client
2. Click and hold on any tab
3. Drag it to a new position
4. Release to drop

The order will be saved automatically and restored on page reload.

## Dependencies

- **react-dnd**: ^16.0.1 (already installed)
- **react-dnd-html5-backend**: ^16.0.1 (already installed)
- DndProvider is already set up in `app/src/features/apiClient/container.tsx`

## Browser Compatibility

Tested and compatible with:
- Chrome/Edge ✅
- Firefox ✅
- Safari ✅
- Opera ✅

## Testing

See [DRAG_DROP_TEST_GUIDE.md](./app/src/componentsV2/Tabs/DRAG_DROP_TEST_GUIDE.md) for detailed testing instructions.

## Future Enhancements

Potential improvements for future iterations:

1. **Keyboard Shortcuts**: Allow reordering via keyboard (Alt+Left/Right arrow)
2. **Drag Handle**: Add explicit drag handle icon for better discoverability
3. **Animation**: Add smooth animation when tabs reorder
4. **Multi-Select**: Allow dragging multiple tabs at once
5. **Workspace Sync**: Sync tab order across devices via workspace settings

## Code Quality

- ✅ TypeScript type safety maintained
- ✅ No ESLint errors
- ✅ Follows existing code patterns in the codebase
- ✅ No breaking changes to existing functionality
- ✅ Backward compatible with existing tab state

## Contributing Guidelines Followed

As per CONTRIBUTING.md:
- ✅ Changes are focused and minimal
- ✅ No breaking changes introduced
- ✅ Follows existing code structure and patterns
- ✅ Documentation provided
