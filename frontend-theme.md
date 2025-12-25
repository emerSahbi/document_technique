# Technical Installation Guide: `frontend-theme`

## Overview

The `frontend-theme` repository provides a unified theme, styles, fonts, icons, and other assets for the CyberRangeᶜᶻ Platform. It is designed to ensure consistency across various frontend applications within the platform.

The code from this repository has been integrated into the [frontend-platform monorepo](https://github.com/cyberrangecz/frontend-platform), where its development and maintenance continue. This repository now primarily serves as the source for the `@crczp/theme` npm package and contains a demo application to showcase its features.

## Usage in Projects

To integrate the `frontend-theme` library into your Angular project:

### 1. Installation

Install the `@crczp/theme` npm package:
```bash
npm install @crczp/theme
```

### 2. Assets

If your project needs to use assets (e.g., images, fonts) provided by the theme, you need to configure your `angular.json` to include them in your build. Add the following to the `assets` array within your project's build options:

```json
"assets": [
    {
        "glob": "**/*",
        "input": "node_modules/@crczp/theme/assets",
        "output": "assets/"
    }
]
```
Afterward, assets can be accessed via the `/assets/` path in your application, for example:
```html
<img src="/assets/logo/logo.svg" alt="CyberRangeᶜᶻ Platform logo">
```

### 3. Styles and Theme

To apply the theme and styles to your project:

*   **Global Application**: Import the main SCSS file in your global `styles.scss` file:
    ```scss
    @import '@crczp/theme/theming/apply-all.scss';
    ```
    Alternatively, you can include it directly in your `angular.json` under the `styles` array:
    ```json
    "styles": [
        "node_modules/@crczp/theme/theming/apply-all.scss"
    ]
    ```
*   **Fine-Grained Control**: For more specific control, you can import individual style files from `@crczp/theme/theming/styles`.

## Development Information

This repository contains the `frontend-theme` library and an example application (`theme-example-app`) to demonstrate its usage.

### Prerequisites for Development

*   **Node.js**: Version `18.19.1` or higher.
*   **Access to Sentinel repository**: You need to configure npm to access the private Sentinel package repository. Add the following lines to your `.npmrc` file:
    ```
    @sentinel:registry=https://gitlab.ics.muni.cz/api/v4/projects/2396/packages/npm/
    //gitlab.ics.muni.cz/api/v4/projects/2396/packages/npm/:_authToken=<YOUR_AUTH_TOKEN>
    ```
    Replace `<YOUR_AUTH_TOKEN>` with a GitLab access token that has `read_registry` and `api` scopes, from a user with access to the Sentinel package repository.

### Running the Demo Application

To run the example application locally:

1.  **Install dependencies**:
    ```bash
    npm install
    ```
2.  **Start the application**:
    ```bash
    npm start
    ```
    The application will be available at `http://localhost:4200/`. It will run with a self-signed certificate, so you may need to accept a security exception in your browser.

### Utility Styles Cheatsheet

The `README.md` in this repository provides a detailed cheatsheet for various utility styles, including:
*   **Color variables and classes**: Using `--primary-<shade>`, `--neutral-<shade>`, `bg-<shade>`, `fg-<shade>`, etc.
*   **Flexbox utilities**: Classes like `vertical-flex`, `horizontal-flex`, `jc-c` (justify-content center), `ai-c` (align-items center), etc.
*   **Size utilities**: `wh-100`, `w-<percent>`, `h-<percent>`, `w-<size>rem`, `mv-1920`.
*   **Spacing utilities**: `g-<size>rem` (gap), `p-<size>rem` (padding), `m-<size>rem` (margin) with optional side specifiers (`-t`, `-l`, `-r`, `-b`).
*   **Scroll and Drag**: `round-scrollbar`, `highlighted-resizer`.
*   **Animations**: `fadeIn`, `slideDown`, `slideUp`, `slideRight`, `slideLeft`, `grow`.

Refer to the original `README.md` for a complete list and options for these utility styles.

## Important Note

As mentioned, active development and ongoing maintenance for this project are now conducted within the `frontend-platform` monorepo. This repository serves primarily as the distribution source for the `@crczp/theme` npm package and a standalone demonstration of the theme's capabilities.
