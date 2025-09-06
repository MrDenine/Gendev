# GenDev - Comprehensive Development Instructions

## Project Overview

**GenDev** is a Next.js 15 application for visual diagram-to-code generation, specifically targeting Flutter app development. The application enables users to create diagrams (flowcharts, wireframes) and automatically generate corresponding Flutter code through an intuitive web interface.

## Technology Stack & Dependencies

### Framework & Core

- **Next.js 15** with App Router and Turbopack
- **TypeScript** with strict configuration for type safety
- **React 19** with modern hooks
- **TailwindCSS 4** with CSS custom properties for theming

### Diagram Editing Libraries

- **React Flow** (`react-flow`, `@reactflow/core`, `@reactflow/controls`, `@reactflow/background`) - For flowcharts, dependency diagrams
- **Konva.js** (`konva`, `react-konva`) - For UI wireframes and custom canvas shapes

### State Management & Data

- **Zustand** - Global state management (preferred over Redux)
- **SWR** - Data fetching and caching
- **React Hook Form** - Form handling and validation
- **Zod** - Schema validation and runtime type checking

### Code Generation & Templates

- **Handlebars** - Template engine for Flutter code generation
- **Prettier** - Code formatting for generated code
- **Archiver** - ZIP file creation for project export
- **UUID** - Unique ID generation

### UI Components

- **Lucide React** - Icons (prefer over other icon libraries)
- **Headless UI** - Accessible component primitives
- **clsx** - Conditional className handling

## Architecture & Directory Structure

```typescript
gendev/
├── app/                          // Next.js App Router
│   ├── dashboard/page.tsx        // Main project management interface
│   ├── editor/[projectId]/page.tsx // Dynamic route for diagram editing
│   ├── api/                      // Backend API endpoints
│   │   ├── projects/route.ts     // Project CRUD operations
│   │   ├── diagrams/route.ts     // Diagram CRUD operations
│   │   └── generate/flutter/route.ts // Flutter code generation
│   ├── globals.css               // Global styles with CSS custom properties
│   ├── layout.tsx               // Root layout with font configuration
│   └── page.tsx                 // Landing page
├── components/
│   ├── DiagramEditor/           // Visual diagram creation tools
│   │   ├── FlowChartEditor.tsx  // React Flow based editor
│   │   ├── WireframeEditor.tsx  // Konva based editor
│   │   └── index.tsx            // Barrel exports
│   ├── CodePreview/             // Generated code display and preview
│   │   ├── PreviewPanel.tsx     // Code preview component
│   │   └── index.tsx
│   ├── ProjectExplorer/         // Project navigation and file management
│   │   ├── ProjectList.tsx      // Project listing component
│   │   ├── DiagramTree.tsx      // Diagram tree navigation
│   │   └── index.tsx
│   └── UI/                      // Reusable UI components
│       ├── Button.tsx           // Button component
│       ├── Modal.tsx            // Modal component
│       └── index.ts             // Barrel exports
├── lib/
│   ├── generators/flutter/      // Flutter-specific code generation engines
│   │   ├── widgetGenerator.ts   // Widget code generation
│   │   ├── navigationGenerator.ts // Navigation code generation
│   │   └── index.ts
│   ├── utils/                   // Shared utility functions
│   │   ├── diagram.ts          // Diagram manipulation utilities
│   │   └── index.ts
│   └── constants.ts             // App-wide constants
├── stores/                      // Zustand state management
│   ├── projectStore.ts         // Project state management
│   ├── diagramStore.ts         // Diagram state management
│   └── index.ts                // Store exports
├── types/                       // TypeScript type definitions
│   ├── project.ts              // Project-related types
│   ├── diagram.ts              // Diagram-related types
│   └── index.ts                // Type exports
├── templates/flutter/           // Handlebars templates for code generation
│   ├── basic-app.hbs           // Basic Flutter app template
│   ├── widget-templates.hbs    // Widget templates
│   └── navigation.hbs          // Navigation templates
└── public/
    └── examples/
        └── sample-diagrams.json // Example diagram data
```

## Core Type Definitions

```typescript
// Always use these exact type definitions:

interface Project {
  id: string;
  name: string;
  description?: string;
  createdAt: Date;
  updatedAt: Date;
}

interface Diagram {
  id: string;
  projectId: string;
  name: string;
  type: "flowchart" | "wireframe" | "dependency";
  data: DiagramData;
  createdAt: Date;
  updatedAt: Date;
}

interface DiagramData {
  nodes: DiagramNode[];
  edges: DiagramEdge[];
  viewport?: { x: number; y: number; zoom: number };
}

interface DiagramNode {
  id: string;
  type: string;
  position: { x: number; y: number };
  data: Record<string, any>;
  style?: Record<string, any>;
}

interface DiagramEdge {
  id: string;
  source: string;
  target: string;
  type?: string;
  data?: Record<string, any>;
}

interface FlutterGenerationOptions {
  projectName: string;
  packageName: string;
  stateManagement: "provider" | "bloc" | "riverpod" | "setState";
  includeMaterialTheme: boolean;
  includeResponsiveDesign: boolean;
}

interface GeneratedCode {
  files: GeneratedFile[];
  structure: ProjectStructure;
}

interface GeneratedFile {
  path: string;
  content: string;
  type: "dart" | "yaml" | "json";
}
```

## Development Patterns

### File Naming & Organization

- **Components**: PascalCase (`DiagramEditor.tsx`, `FlowChartEditor.tsx`)
- **Hooks**: camelCase with 'use' prefix (`useProjectStore.ts`, `useDiagramData.ts`)
- **Utilities**: camelCase (`diagramUtils.ts`, `flutterGenerator.ts`)
- **Types**: PascalCase with descriptive names (`ProjectTypes.ts`, `DiagramTypes.ts`)
- **API routes**: lowercase (`projects/route.ts`, `generate-flutter/route.ts`)
- **Index files**: Re-export components for clean imports
- **Group related functionality** in feature directories

### Zustand Store Patterns

```typescript
// Follow this pattern for all Zustand stores:

import { create } from "zustand";

interface StoreState {
  // State properties
  data: SomeType[];
  loading: boolean;
  error: string | null;
}

interface StoreActions {
  // Action methods
  fetchData: () => Promise<void>;
  addItem: (item: SomeType) => void;
  updateItem: (id: string, updates: Partial<SomeType>) => void;
  removeItem: (id: string) => void;
  reset: () => void;
}

type Store = StoreState & StoreActions;

export const useStoreName = create<Store>((set, get) => ({
  // Initial state
  data: [],
  loading: false,
  error: null,

  // Actions
  fetchData: async () => {
    set({ loading: true, error: null });
    try {
      // API call logic
      set({ data: result, loading: false });
    } catch (error) {
      set({ error: error.message, loading: false });
    }
  },

  addItem: (item) =>
    set((state) => ({
      data: [...state.data, item],
    })),

  updateItem: (id, updates) =>
    set((state) => ({
      data: state.data.map((item) => (item.id === id ? { ...item, ...updates } : item)),
    })),

  removeItem: (id) =>
    set((state) => ({
      data: state.data.filter((item) => item.id !== id),
    })),

  reset: () => set({ data: [], loading: false, error: null }),
}));
```

### API Route Patterns

```typescript
// Pattern for Next.js API routes with proper error handling:

import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

// Request validation schema
const CreateProjectSchema = z.object({
  name: z.string().min(1).max(100),
  description: z.string().optional(),
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const validatedData = CreateProjectSchema.parse(body);

    // Business logic here
    const project = await createProject(validatedData);

    return NextResponse.json(project, { status: 201 });
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ error: "Validation failed", details: error.errors }, { status: 400 });
    }

    return NextResponse.json({ error: "Internal server error" }, { status: 500 });
  }
}

export async function GET(request: NextRequest) {
  // GET logic with proper error handling
}

export async function PUT(request: NextRequest) {
  // PUT logic with validation
}

export async function DELETE(request: NextRequest) {
  // DELETE logic with proper responses
}
```

### Component Architecture

#### React Flow Components

```typescript
// Pattern for React Flow diagram editors:

import { ReactFlow, Node, Edge, useNodesState, useEdgesState, Background, Controls, MiniMap } from 'react-flow';

interface FlowEditorProps {
  diagramId: string;
  initialData?: DiagramData;
  onSave: (data: DiagramData) => void;
  readOnly?: boolean;
}

export function FlowEditor({ diagramId, initialData, onSave, readOnly }: FlowEditorProps) {
  const [nodes, setNodes, onNodesChange] = useNodesState(initialData?.nodes || []);
  const [edges, setEdges, onEdgesChange] = useEdgesState(initialData?.edges || []);

  // Always include these controls
  return (
    <div className="h-full w-full">
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        fitView
      >
        <Background />
        <Controls />
        <MiniMap />
      </ReactFlow>
    </div>
  );
}
```

#### Konva Components

```typescript
// Pattern for Konva canvas editors:

import { Stage, Layer, Rect, Text } from 'react-konva';

interface CanvasEditorProps {
  width: number;
  height: number;
  elements: CanvasElement[];
  onElementsChange: (elements: CanvasElement[]) => void;
}

export function CanvasEditor({ width, height, elements, onElementsChange }: CanvasEditorProps) {
  return (
    <Stage width={width} height={height}>
      <Layer>
        {elements.map((element) => (
          // Render elements based on type
        ))}
      </Layer>
    </Stage>
  );
}
```

## Code Generation Pipeline

### Core Workflow

1. User creates diagram in `DiagramEditor` (React Flow or Konva based)
2. Diagram data stored via API (`api/diagrams/`)
3. Code generation triggered (`api/generate/flutter/`)
4. Generated code previewed in `CodePreview`
5. Code packaged and exported (using `archiver`)

### Flutter Code Generation Patterns

```typescript
// Pattern for Flutter code generators:

interface FlutterGenerator {
  generateWidget(node: DiagramNode): string;
  generateNavigation(nodes: DiagramNode[], edges: DiagramEdge[]): string;
  generateStateManagement(stateNodes: DiagramNode[]): string;
  generateProject(diagram: Diagram, options: FlutterGenerationOptions): GeneratedCode;
}

// Widget generation example using Handlebars
function generateWidget(node: DiagramNode): string {
  const template = `
class {{className}} extends StatelessWidget {
  const {{className}}({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return {{widgetContent}};
  }
}`;

  return Handlebars.compile(template)({
    className: node.data.className,
    widgetContent: generateWidgetContent(node),
  });
}
```

### Template Organization

- Templates in `templates/flutter/` use `.hbs` extension
- Widget generators create reusable Flutter components
- Navigation generators handle routing and screen structure
- Each generator exports via `index.ts` for clean imports

## Development Workflow

### Local Development Commands

```bash
npm run dev --turbopack    # Start development server with Turbopack
npm run build --turbopack  # Build for production with Turbopack
npm run start             # Start production server
npm run lint              # Run ESLint
npm run type-check        # TypeScript checking
npm run format            # Format code with Prettier
```

### Path Resolution

- Use `@/` alias for root imports (configured in `tsconfig.json`)
- Example: `import { Button } from '@/components/UI'`
- Example: `import { useProjectStore } from '@/stores'`

### Styling Conventions

```typescript
// Use these consistent Tailwind class patterns:

// Layout classes
const LAYOUT_CLASSES = {
  container: "mx-auto max-w-7xl px-4 sm:px-6 lg:px-8",
  sidebar: "w-64 bg-gray-50 border-r border-gray-200",
  main: "flex-1 overflow-auto",
  card: "bg-white rounded-lg border border-gray-200 shadow-sm",
};

// Interactive elements
const INTERACTIVE_CLASSES = {
  button: {
    primary: "bg-primary-600 hover:bg-primary-700 text-white px-4 py-2 rounded-lg font-medium",
    secondary: "bg-gray-100 hover:bg-gray-200 text-gray-900 px-4 py-2 rounded-lg font-medium",
    danger: "bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded-lg font-medium",
  },
  input:
    "block w-full rounded-lg border border-gray-300 px-3 py-2 focus:border-primary-500 focus:ring-1 focus:ring-primary-500",
};

// Status colors
const STATUS_COLORS = {
  success: "text-green-600 bg-green-50 border-green-200",
  error: "text-red-600 bg-red-50 border-red-200",
  warning: "text-yellow-600 bg-yellow-50 border-yellow-200",
  info: "text-blue-600 bg-blue-50 border-blue-200",
};
```

- **TailwindCSS 4** with CSS custom properties
- **Dark/light mode** via CSS `prefers-color-scheme`
- **Theme tokens**: `--background`, `--foreground`, font variables
- **Responsive design** with mobile-first approach

## Key Integration Points

### External Dependencies

- **React Flow**: Diagram node/edge management
- **Konva**: Canvas-based drawing operations
- **Handlebars**: Template-driven code generation
- **Archiver**: Code export and packaging

### Error Handling Patterns

```typescript
// Consistent error handling across the application:

// In API routes
try {
  // Logic here
} catch (error) {
  console.error('Operation failed:', error);

  if (error instanceof ValidationError) {
    return NextResponse.json({ error: error.message }, { status: 400 });
  }

  if (error instanceof NotFoundError) {
    return NextResponse.json({ error: 'Resource not found' }, { status: 404 });
  }

  return NextResponse.json({ error: 'Internal server error' }, { status: 500 });
}

// In components with error boundaries
interface ErrorBoundaryState {
  hasError: boolean;
  error?: Error;
}

class ErrorBoundary extends Component<PropsWithChildren, ErrorBoundaryState> {
  constructor(props: PropsWithChildren) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): ErrorBoundaryState {
    return { hasError: true, error };
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />;
    }

    return this.props.children;
  }
}
```

## Constants and Configuration

```typescript
// Use these exact constants throughout the application:

export const APP_CONFIG = {
  NAME: "GenDev",
  VERSION: "1.0.0",
  DESCRIPTION: "Transform diagrams into Flutter code",
} as const;

export const DIAGRAM_TYPES = {
  FLOWCHART: "flowchart",
  WIREFRAME: "wireframe",
  DEPENDENCY: "dependency",
} as const;

export const FLUTTER_GENERATORS = {
  WIDGET: "widget",
  NAVIGATION: "navigation",
  STATE_MANAGEMENT: "state-management",
  API_SERVICE: "api-service",
} as const;

export const SUPPORTED_STATE_MANAGEMENT = {
  PROVIDER: "provider",
  BLOC: "bloc",
  RIVERPOD: "riverpod",
  SET_STATE: "setState",
} as const;
```

## Important Development Guidelines

1. **Always use TypeScript** - Never suggest plain JavaScript
2. **Prefer Zustand over useState** for complex state management
3. **Use SWR for data fetching** instead of useEffect + fetch
4. **Follow the exact file structure** and naming conventions
5. **Use the defined type interfaces** exactly as specified
6. **Import from the correct paths** using the @ aliases
7. **Include proper error handling** in all async operations
8. **Use consistent Tailwind class patterns** as outlined
9. **Generate responsive classes** for mobile-first design
10. **Include proper TypeScript generics** for reusable components
11. **Prioritize type safety** throughout the codebase
12. **Maintain feature-based organization** for scalability
13. **Ensure all new diagram types integrate** with the Flutter generation pipeline

## Testing Patterns

```typescript
// Component testing with React Testing Library:
import { render, screen, fireEvent } from '@testing-library/react';
import { expect, test, vi } from 'vitest';

test('should render diagram editor', () => {
  const mockOnSave = vi.fn();

  render(
    <FlowEditor
      diagramId="test-diagram"
      onSave={mockOnSave}
    />
  );

  expect(screen.getByRole('button', { name: /save/i })).toBeInTheDocument();
});

// API route testing:
test('POST /api/projects should create project', async () => {
  const response = await fetch('/api/projects', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'Test Project' }),
  });

  expect(response.status).toBe(201);
  const project = await response.json();
  expect(project.name).toBe('Test Project');
});
```

---

This comprehensive guide ensures consistent development practices across the GenDev codebase, focusing on the core mission of transforming visual diagrams into high-quality Flutter code through an intuitive web interface.
