# 🏠 Shell App - Module Federation Host

This is the **Shell Application** (Host) that orchestrates and loads multiple microfrontends using Angular Module Federation.

## 🎯 **Purpose**
- Acts as the main container/host application
- Dynamically loads remote microfrontends (feature apps)
- Manages routing between different microfrontends
- Provides shared dependencies to remote apps

## 📦 **Dependencies**

### **Essential Module Federation Dependencies**
```json
{
  "dependencies": {
    "@angular-architects/module-federation": "^14.2.3"
  },
  "devDependencies": {
    "ngx-build-plus": "^13.0.1"
  }
}
```

## 🚀 **Setup Instructions**

### **1. Install Dependencies**
```bash
npm install
```

### **2. Start Development Server**
```bash
npm start
# Runs on http://localhost:4200
```

### **3. Build for Production**
```bash
npm run build
```

## ⚙️ **Configuration**

### **Environment URLs**
Configure remote microfrontend URLs in environment files:

**Development** (`src/environments/environment.ts`):
```typescript
export const environment = {
  production: false,
  mfe1URL: 'http://localhost:5000', // Local feature app
};
```

**Production** (`src/environments/environment.prod.ts`):
```typescript
export const environment = {
  production: true,
  mfe1URL: 'https://your-s3-bucket.s3.amazonaws.com/mfe1', // S3 deployed feature app
};
```

### **Webpack Configuration**
- **File**: `webpack.config.js`
- **Type**: Host configuration
- **Shared Dependencies**: Angular core, common, router
- **Output**: ES modules for development

### **Dynamic Loading**
Remote modules are loaded using `loadRemoteModule()`:

```typescript
function loadMFE(url: string) {
  return loadRemoteModule({
    type: 'script',
    remoteName: 'mfe1',
    remoteEntry: `${url}/remoteEntry.js`,
    exposedModule: './Module'
  })
  .then(m => m.Mfe1Module)
  .catch((error) => {
    console.error('Failed to load MFE from:', url, error);
    return import('./error-page/error-page.module').then(m => m.ErrorPageModule);
  });
}
```

## 📂 **Project Structure**
```
shell-app/
├── src/
│   ├── app/
│   │   ├── app-routing.module.ts    # MFE routing configuration
│   │   ├── error-page/              # Fallback error page
│   │   └── ...
│   ├── environments/                # Environment configurations
│   └── decl.d.ts                   # TypeScript declarations
├── webpack.config.js               # Module Federation config
└── package.json
```

## 🌐 **Routes**
- `/` → Redirects to `/mfe1`
- `/mfe1` → Loads Feature1 microfrontend dynamically

## 🔧 **Development**

### **Adding New Microfrontends**
1. Add environment URL for the new MFE
2. Create loading function in `app-routing.module.ts`
3. Add route configuration
4. Add TypeScript declaration in `decl.d.ts`

### **Error Handling**
- Failed remote loads fallback to error page
- Console logging for debugging
- Graceful degradation

## 🚢 **Deployment**

### **Local Development**
```bash
npm start
```

### **Production Build**
```bash
npm run build
# Output: dist/shell/
```

### **S3/CloudFront**
- Deploy `dist/shell/` contents to your hosting platform
- Update environment URLs to point to remote MFE locations
- Ensure CORS configuration allows cross-origin loading

## 🛠️ **Troubleshooting**

### **Common Issues**
1. **CORS Errors**: Ensure remote apps use `type: 'script'` loading
2. **404 Errors**: Verify remote app URLs in environment files
3. **Module Not Found**: Check exposed module names match

### **Debug Mode**
Enable verbose logging in the browser console to debug module federation issues.

## 📚 **Key Files**
- `webpack.config.js` - Module Federation host configuration
- `src/app/app-routing.module.ts` - Dynamic MFE loading
- `src/environments/` - Environment-specific URLs
- `src/decl.d.ts` - TypeScript declarations for remote modules