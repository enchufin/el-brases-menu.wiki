Para configurar los Alias en el proyecto y evitar estar poniendo las rutas relativas

1. ejecuta
```bash 
pnpm install vite-tsconfig-paths --save-dev
```
2. configura `vite.config.js`

```jsx
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@hooks': '/src/hooks',
      '@components': '/src/components',
      '@contexts': '/src/contexts',
      '@data': '/src/data',
      '@assets': '/src/assets',
    },
  },
});
```