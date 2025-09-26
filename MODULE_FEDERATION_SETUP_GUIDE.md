# 🏗️ Angular Module Federation Setup Guide

## 📋 **Quick Reference: Shell App vs Feature App**

| Aspect | Shell App (Host) | Feature App (Remote) |
|--------|------------------|---------------------|
| **Purpose** | Container/Orchestrator | Feature Provider |
| **Port** | 4200 (default) | 5000+ |
| **Type** | Host | Remote |
| **Webpack Config** | Host configuration | Remote configuration |
| **Exposes** | Nothing | Modules/Components |
| **Consumes** | Remote modules | Nothing |
| **Deployment** | Any hosting platform | S3/CloudFront optimized |

## 🎯 **Common Dependencies (Both Apps)**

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

## 🚀 **Shell App Setup (Host)**

### **1. Create & Setup**
```bash
ng new shell-app --routing --style=scss
cd shell-app
npm install @angular-architects/module-federation@^14.2.3
npm install --save-dev ngx-build-plus@^13.0.1
ng add @angular-architects/module-federation --project shell --port 4200 --type host
```

### **2. Key Configuration**
```javascript
// webpack.config.js
new ModuleFederationPlugin({
  library: { type: "module" },
  shared: share({
    "@angular/core": { singleton: true, strictVersion: true },
    "@angular/common": { singleton: true, strictVersion: true },
    "@angular/router": { singleton: true, strictVersion: true }
  })
})
```

### **3. Dynamic Loading**
```typescript
// app-routing.module.ts
function loadMFE(url: string) {
  return loadRemoteModule({
    type: 'script',
    remoteName: 'mfe1',
    remoteEntry: `${url}/remoteEntry.js`,
    exposedModule: './Module'
  })
}
```

## 🎨 **Feature App Setup (Remote)**

### **1. Create & Setup**
```bash
ng new feature-app --routing --style=scss
cd feature-app
npm install @angular-architects/module-federation@^14.2.3
npm install --save-dev ngx-build-plus@^13.0.1
ng add @angular-architects/module-federation --project feature --port 5000 --type remote
```

### **2. Key Configuration (S3/CORS Compatible)**
```javascript
// webpack.config.js
module.exports = {
  mode: 'production',
  output: {
    uniqueName: "mfe1",
    publicPath: "auto",
    scriptType: "text/javascript"
  },
  experiments: {
    outputModule: false
  },
  target: 'web',
  plugins: [
    new ModuleFederationPlugin({
      library: { type: "var", name: "mfe1" },
      runtime: false,
      name: "mfe1",
      filename: "remoteEntry.js",
      exposes: {
        './Module': './src/app/feature/feature.module.ts'
      },
      shared: share({
        "@angular/core": { singleton: true, strictVersion: true },
        "@angular/common": { singleton: true, strictVersion: true },
        "@angular/router": { singleton: true, strictVersion: true }
      })
    })
  ]
};
```

### **3. Exposed Module**
```typescript
// feature.module.ts
@NgModule({
  declarations: [FeatureComponent],
  imports: [CommonModule, FeatureRoutingModule]
})
export class FeatureModule { }
```

## 🌐 **Environment Configuration**

### **Shell App Environments**
```typescript
// environment.ts (Development)
export const environment = {
  production: false,
  mfe1URL: 'http://localhost:5000'
};

// environment.prod.ts (Production)
export const environment = {
  production: true,
  mfe1URL: 'https://your-cdn.com/mfe1'
};
```

## 🚢 **Deployment Strategy**

### **Feature App → S3/CloudFront**
1. Build: `npm run build`
2. Upload `dist/mfe1/` to S3
3. Configure CORS and public access
4. Set up CloudFront distribution
5. Update shell app environment with CDN URL

### **Shell App → Any Platform**
1. Build: `npm run build`
2. Deploy `dist/shell/` to hosting platform
3. Environment variables point to remote MFE URLs

## 🔧 **Development Workflow**

### **Local Development**
```bash
# Terminal 1 - Feature App
cd feature-app && npm start  # localhost:5000

# Terminal 2 - Shell App  
cd shell-app && npm start    # localhost:4200
```

### **Production Testing**
1. Deploy feature app to S3
2. Update shell app environment to S3 URL
3. Test shell app locally with remote S3 feature
4. Deploy shell app to production

## ⚙️ **Key Differences Summary**

### **Shell App (Host)**
- **Webpack**: Host configuration, no exposes
- **Loading**: Dynamic `loadRemoteModule()`
- **Routing**: Routes to remote modules
- **Environment**: URLs of remote apps
- **Deployment**: Standard web hosting

### **Feature App (Remote)**
- **Webpack**: Remote configuration with exposes
- **Loading**: Passive, gets loaded by host
- **Routing**: Internal feature routing
- **Environment**: Standalone configuration
- **Deployment**: S3/CDN optimized with CORS

## 🛠️ **Troubleshooting**

### **Common Issues**
1. **CORS Errors**: Use `type: 'script'` in loadRemoteModule
2. **404 Not Found**: Check remote app URLs
3. **Module Not Found**: Verify exposed module paths
4. **Version Conflicts**: Ensure shared dependencies match

### **Debug Tips**
- Check browser Network tab for failed loads
- Verify `remoteEntry.js` is accessible
- Test remote apps in isolation first
- Use console logging in loadMFE functions

## 📚 **Best Practices**

1. **Independent Development**: Feature apps should run standalone
2. **Shared Dependencies**: Use singleton pattern for Angular core
3. **Error Handling**: Implement fallbacks for failed remote loads
4. **Version Management**: Keep shared dependency versions aligned
5. **CORS Configuration**: Proper S3/CloudFront setup for cross-origin
6. **Build Optimization**: Script-compatible builds for production
