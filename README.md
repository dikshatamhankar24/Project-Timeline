# 🧭 Project Timeline

A clean and interactive **Project Timeline** built with **React**, **TypeScript**, and **Tailwind CSS** — designed to visually organize tasks across different teams like *Frontend*, *Backend*, and *Design*.  

It helps track progress, deadlines, and dependencies in a simple timeline interface.

## 🚀 Features

✅ Interactive timeline grid with draggable tasks  
✅ Each team section (Frontend, Backend, Design) with collapsible lists  
✅ Task color customization and progress slider  
✅ Smooth animations using Framer Motion  
✅ “Today” line indicator for current date  
✅ Responsive and modern UI built with Tailwind CSS  
✅ Built entirely with React + TypeScript


## 🧩 Tech Stack

- **React**Vite
- **TypeScript**
- **Tailwind CSS**
- **Framer Motion**
- Custom hooks (`useTimeline`, `useDragAndDrop`, etc.)

## 📁 Folder Structure
src/
├─ assets/ 
│
├─ components/
│ ├─ Timeline/ 
│ │ ├─ TimelineView.tsx
│ │ ├─ TimelineGrid.tsx
│ │ ├─ TimelineRow.tsx
│ │ ├─ TaskBar.tsx
│ │ ├─ DependencyLine.tsx
│ │ ├─ TaskDetailSidebar.tsx
│ │ ├─ TimelineView.stories.tsx
│ │ └─ TimelineView.types.ts
│ │
│ ├─ primitives/
│ │ ├─ Button.tsx
│ │ ├─ Modal.tsx
│ │ └─ Slider.tsx
│
├─ hooks/ 
│ ├─ useTimeline.ts
│ ├─ useDragAndDrop.ts
│ ├─ useZoom.ts
│ └─ useScrollSync.ts
│
├─ utils/
│ ├─ date.utils.ts
│ ├─ position.utils.ts
│ ├─ dependency.utils.ts
│ ├─ validation.utils.ts
│ └─ formatting.utils.ts
│
├─ types/ # TypeScript interfaces
│ └─ timeline.types.ts
│
├─ constants/ # Global constants
│ └─ timeline.constants.ts
│
├─ styles/
│ ├─ global.css
│ └─ animation.css
│
├─ App.tsx
├─ App.css
├─ main.tsx 
└─ index.css
