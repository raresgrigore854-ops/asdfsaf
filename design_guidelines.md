# Design Guidelines: File Upload & Download Platform

## Design Approach
**Selected Framework**: Material Design principles with clean, utility-focused execution
**Rationale**: This is a function-first application where clarity, usability, and visual feedback are paramount. The design should feel modern and professional while keeping the focus on the core functionality.

## Typography System
- **Primary Font**: Inter or Roboto (via Google Fonts CDN)
- **Headings**: Font weight 600-700, sizes: text-3xl (main title), text-xl (section headers), text-lg (subsections)
- **Body Text**: Font weight 400, text-base for primary content, text-sm for labels/metadata
- **File Names**: Font weight 500, monospace for technical details (file sizes, timestamps)

## Layout & Spacing System
**Spacing Units**: Use Tailwind units of 2, 4, 6, 8, 12, and 16 for consistent rhythm
- Container: max-w-4xl mx-auto px-6
- Section Padding: py-12 (mobile), py-16 (desktop)
- Component Gaps: gap-6 for cards, gap-4 for list items
- Inner Padding: p-6 for cards, p-4 for smaller components

## Page Structure

### Header Section
- Clean header with app name/logo (text-2xl font-bold)
- Minimal height (py-6)
- Subtle bottom border for definition
- No navigation needed (single-page application)

### Main Content Area
**Upload Zone** (Primary Focus):
- Large, prominent upload area (min-h-64)
- Dashed border (border-2 border-dashed) for visual clarity
- Rounded corners (rounded-lg)
- Centered content with icon, heading, and instruction text
- "Browse files" button positioned below instructions
- Drag-and-drop visual feedback states (active/hover)
- File type/size limit information displayed subtly below

**File List Section**:
- Card-based layout for each uploaded file
- Each card displays: file icon, file name, file size, upload timestamp, download button
- Grid layout: grid-cols-1 md:grid-cols-2 gap-6
- Empty state message when no files uploaded
- Cards have subtle shadow (shadow-sm) and rounded corners (rounded-lg)

### Footer
- Minimal footer with deployment info or helpful tips (py-8)
- Centered, text-sm, subdued styling

## Component Library

### Upload Area Component
- Large clickable area with icon (cloud upload icon from Heroicons)
- Icon size: w-16 h-16
- Instruction hierarchy: main heading (text-xl), secondary text (text-sm)
- File input hidden, styled button for browse action

### File Card Component
- Structured layout: icon left, details center, action button right
- File type icon (document icon from Heroicons) w-12 h-12
- File metadata stacked vertically with spacing (space-y-1)
- Download button: solid, prominent, right-aligned
- Delete option: small icon button, subtle styling

### Button Styles
- Primary buttons: px-6 py-3, rounded-lg, font-medium
- Secondary/icon buttons: p-2, rounded
- Clear visual hierarchy between primary actions (upload/download) and secondary (delete)

### Status Indicators
- Upload progress: linear progress bar (h-2, rounded-full)
- Success/error states: toast notifications or inline messages
- File processing: subtle loading spinner

## Interaction Patterns
- Drag-and-drop: Clear visual feedback with border color change and background treatment
- File selection: Immediate visual confirmation when file chosen
- Download: Single-click download trigger, no confirmation needed
- Delete: Confirmation step to prevent accidental removal

## Responsive Behavior
- Mobile (base): Single column layout, full-width upload area, stacked file cards
- Tablet (md:): Two-column file grid, maintained upload area prominence
- Desktop (lg:): Optimal spacing utilization, generous padding

## Accessibility Considerations
- Clear focus states on all interactive elements (ring-2 ring-offset-2)
- Descriptive labels for screen readers
- Keyboard navigation support throughout
- Sufficient color contrast for all text
- Clear error messaging

## Images
**No hero image required** - This is a utility application where functionality takes precedence. Use icons from Heroicons exclusively:
- Cloud upload icon for upload area
- Document icon for file type representations
- Download icon for download buttons
- Trash icon for delete actions

Icons should be simple, clean, and consistently sized throughout the interface.