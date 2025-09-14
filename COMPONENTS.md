# Component & File Documentation

This document provides a detailed summary of all major components and files in the repository. Each entry covers its purpose, props, return value, and workflow integration.

---

## App Structure

### `src/app/layout.tsx`
- **Purpose:** Root layout for all pages; sets up global providers and styles.
- **Props:** `children` (React nodes).
- **Returns:** HTML structure, wraps children with `FooterProvider`, `DataProvider`, and `ClientLayoutContent`.
- **Workflow:** Loads on every page, initializes context and global styles.

### `src/app/page.tsx`
- **Purpose:** Home page; entry point for dashboard.
- **Props:** None.
- **Returns:** `<Dashboard />` inside `<DataProvider />`.
- **Workflow:** First page loaded; triggers dashboard rendering.

### `src/app/ClientLayoutContent.tsx`
- **Purpose:** Layout wrapper for client-side content.
- **Props:** `children` (React nodes).
- **Returns:** Renders children.
- **Workflow:** Used in layout to wrap all page content.

---

## Main Components

### `components/dashboard.js`
- **Purpose:** Main dashboard view; orchestrates layout, tabs, and data visualization.
- **Props:** None directly; uses context (`FooterContext`, `DataContext`).
- **Returns:** Header, graphs, history, reports, alerts, metrics, status cards.
- **Workflow:** Loads on home page, manages tab/view state, triggers GSAP animations, displays real-time data.

### `components/data-context.js`
- **Purpose:** Provides global CAN data state and WebSocket connection.
- **Props:** None; wraps children in context.
- **Returns:** Context provider for CAN data, connection status, history, alerts.
- **Workflow:** Handles WebSocket connection, decodes CAN frames, merges data, exposes hooks for components.

### `components/websocketurl.js`
- **Purpose:** Factory for WebSocket connection to ESP32.
- **Props:** None.
- **Returns:** Returns a new WebSocket instance.
- **Workflow:** Used by `data-context.js` to stream real-time CAN data.

### `components/canDecoder.js`
- **Purpose:** Decodes raw CAN frames into structured signals.
- **Props:** None.
- **Returns:** Decoded signal objects for each CAN message type.
- **Workflow:** Used by `data-context.js` to process incoming CAN data.

### `components/critical-alerts-list.js`
- **Purpose:** Defines all critical alert codes and icons.
- **Props:** None.
- **Returns:** Array of alert objects.
- **Workflow:** Used by alert components to display critical alerts.

### `components/warning-alerts-list.js`
- **Purpose:** Defines all warning alert codes and icons.
- **Props:** None.
- **Returns:** Array of alert objects; `getCustomMessage(code)` returns human-readable messages.
- **Workflow:** Used by alert components to display warning alerts.

### `components/FooterContext.js`
- **Purpose:** Provides context for footer state (fixed positioning).
- **Props:** `children`.
- **Returns:** Context provider.
- **Workflow:** Used in layout to manage footer behavior.

---

## Metric Graph Components (`components/metrics/*.tsx`)
Each metric component visualizes a specific telemetry signal over time. All follow a similar pattern:

- **Purpose:** Render a graph for a specific CAN metric (e.g., motor speed, temperature, current, drive modes).
- **Props:** None; use `useData()` for history.
- **Returns:** SVG graph visualizing metric over time.
- **Workflow:** Consumes CAN data history, renders live graph.

#### Examples:
- **AcCurrMeaRms.tsx:** Graphs AC current RMS.
- **Brake.tsx:** Graphs brake status (on/off).
- **CtlrTemp.tsx, CtlrTemp1.tsx, CtlrTemp2.tsx:** Graphs controller temperatures.
- **DcBusVolt.tsx:** Graphs DC bus voltage.
- **EcoBoost.tsx:** Graphs EcoBoost mode status.
- **Forward.tsx:** Graphs forward drive mode status.
- **LimpHomeMode.tsx:** Graphs Limp Home mode status.
- **MtrSpd.tsx:** Graphs motor speed.
- **MtrTemp.tsx:** Graphs motor temperature.
- **RegenMode.tsx:** Graphs regenerative braking mode status.
- **Reverse.tsx:** Graphs reverse drive mode status.
- **ThrotVolt.tsx:** Graphs throttle voltage.

---

## Other Key Components

### `components/ui/card.js`
- **Purpose:** UI primitives for card layouts.
- **Props:** `children`, `className`, other HTML props.
- **Returns:** Styled divs for card and card content.
- **Workflow:** Used throughout dashboard for consistent UI.

### `components/animated-counter.js`
- **Purpose:** Animated number counter for metrics.
- **Props:** `value` (number).
- **Returns:** `<span>` with animated count.
- **Workflow:** Used in metric cards for smooth value transitions.

### `components/compact-thermometer.js` / `components/detailed-thermometer.js`
- **Purpose:** Visual thermometer components for temperature metrics.
- **Props:** `value`, `max`, `width`, `height`, `color`, `orientation`.
- **Returns:** SVG thermometer visualization.
- **Workflow:** Used in temperature metric cards.

### `components/odometer.js`
- **Purpose:** Odometer-style gauge for metrics.
- **Props:** `value`, `max`, `unit`, `color`.
- **Returns:** SVG gauge.
- **Workflow:** Used for metrics like speed or distance.

### `components/graph-container.js`
- **Purpose:** Container for rendering multiple metric graphs (individual, overlay, quad modes).
- **Props:** `mode`, `fullView`, `darkMode`.
- **Returns:** Graphs for selected metrics.
- **Workflow:** Used in dashboard to display graphs in different layouts.

### `components/header.js`
- **Purpose:** Dashboard header with navigation and status.
- **Props:** `darkMode`, `toggleTheme`, `isConnected`, `currentView`, `setCurrentView`.
- **Returns:** Header UI.
- **Workflow:** Top navigation and status bar.

### `components/history-view.js`
- **Purpose:** Displays historical CAN data with pagination and export options.
- **Props:** None.
- **Returns:** Table of historical data, export buttons.
- **Workflow:** Used in dashboard for viewing/exporting past data.

### `components/performance-metrics.js`
- **Purpose:** Displays key performance metrics and trends.
- **Props:** None.
- **Returns:** Metric cards with trend icons and colors.
- **Workflow:** Used in dashboard for summary metrics.

### `components/enhanced-status-cards.js`
- **Purpose:** Displays enhanced status cards for system health and temperature.
- **Props:** `showOnlyStatusGroups`, `showOnlySensorHealth`, `showOnlyTemperature`.
- **Returns:** Status cards.
- **Workflow:** Used in dashboard for detailed system status.

### `components/status-cards.js`
- **Purpose:** Displays basic status cards for system health and measurements.
- **Props:** None.
- **Returns:** Status cards.
- **Workflow:** Used in dashboard for quick status overview.

### `components/system-alerts.js`
- **Purpose:** Displays current system alerts (critical and warning).
- **Props:** None.
- **Returns:** Alert cards.
- **Workflow:** Used in dashboard for real-time alerting.

### `components/reports-section.jsx`
- **Purpose:** Displays daily reports and allows PDF export.
- **Props:** None.
- **Returns:** Report UI, PDF export button.
- **Workflow:** Used in dashboard for daily summaries and reporting.

### `components/reports-fixed-section.js`
- **Purpose:** Displays fixed daily reports (for demo/testing).
- **Props:** None.
- **Returns:** Report UI, PDF export button.
- **Workflow:** Used in dashboard for demo data.

### `components/reports-fixed-data.js`
- **Purpose:** Generates fixed report data for demo/testing.
- **Props:** None.
- **Returns:** Fixed report data object.
- **Workflow:** Used by `reports-fixed-section.js`.

### `components/sampleWebSocketData.js`
- **Purpose:** Provides sample WebSocket data for testing.
- **Props:** None.
- **Returns:** Sample data object.
- **Workflow:** Used for development/testing.

---

This covers all major components and files. Each is documented with its purpose, props, return value, and workflow integration.
