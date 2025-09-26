# 🎨 Feature1 App - Module Federation Remote

This is a **Feature Application** (Remote) that exposes functionality to be consumed by the Shell Application using Angular Module Federation.

## 🎯 **Purpose**
- Standalone Angular application that can run independently
- Exposes modules/components for consumption by shell applications
- Optimized for S3/CloudFront deployment with CORS compatibility
- Script-compatible build for cross-origin loading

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
# Runs on http://localhost:5000
```

### **3. Build for Production (S3/CloudFront Ready)**
```bash
npm run build
# Output: dist/mfe1/
```

## ⚙️ **Configuration**

### **Webpack Configuration (Script-Compatible)**
Key configuration for cross-origin deployment:

```javascript
module.exports = {
  mode: 'production',
  output: {
    uniqueName: "mfe1",
    publicPath: "auto",
    scriptType: "text/javascript"  // CORS compatibility
  },
  experiments: {
    outputModule: false             // Traditional script output
  },
  target: 'web',
  plugins: [
    new ModuleFederationPlugin({
      library: { type: "var", name: "mfe1" },  // Variable-based library
      runtime: false,                          // Disable ES module runtime
      
      name: "mfe1",
      filename: "remoteEntry.js",
      exposes: {
        './Module': './src/app/mfe1/mfe1.module.ts',  // Exposed module
      },
      
      shared: {
        "@angular/core": { singleton: true, strictVersion: true },
        "@angular/common": { singleton: true, strictVersion: true },
        "@angular/router": { singleton: true, strictVersion: true }
      }
    })
  ]
};
```

### **Angular Configuration**
Update `angular.json` to use custom webpack config:

```json
{
  "build": {
    "builder": "ngx-build-plus:browser",
    "options": {
      "extraWebpackConfig": "webpack.config.js"
    }
  },
  "serve": {
    "builder": "ngx-build-plus:dev-server",
    "options": {
      "extraWebpackConfig": "webpack.config.js"
    }
  }
}
```

## 📂 **Project Structure**
```
feature1-app/
├── src/
│   ├── app/
│   │   ├── mfe1/
│   │   │   ├── mfe1.module.ts       # Exposed module
│   │   │   ├── mfe1.component.ts    # Main feature component
│   │   │   └── mfe1-routing.module.ts
│   │   └── ...
├── dist/mfe1/                      # Build output for S3
│   ├── remoteEntry.js              # Module Federation entry point
│   ├── *.js                        # Application chunks
│   └── index.html
├── webpack.config.js               # Module Federation config
└── package.json
```

## 🎨 **Exposed Module**

### **Module Configuration**
The feature module that gets exposed:

```typescript
// src/app/mfe1/mfe1.module.ts
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { Mfe1RoutingModule } from './mfe1-routing.module';
import { Mfe1Component } from './mfe1.component';

@NgModule({
  declarations: [
    Mfe1Component
  ],
  imports: [
    CommonModule,
    Mfe1RoutingModule
  ]
})
export class Mfe1Module { }
```

## 🌐 **Deployment to S3/CloudFront**

### **Build Process**
```bash
npm run build
# Creates optimized, script-compatible build in dist/mfe1/
```

### **S3 Upload**
Upload contents of `dist/mfe1/` to your S3 bucket:
```bash
aws s3 sync dist/mfe1/ s3://your-bucket-name/mfe1/ --acl public-read
```

### **Key Files for S3**
- `remoteEntry.js` - Main entry point (must be publicly accessible)
- `*.js` - Application chunks
- `index.html` - Standalone app entry
- `*.css` - Stylesheets

### **CloudFront Configuration**
- Enable CORS headers
- Set appropriate cache policies
- Invalidate cache after deployments

### **S3 CORS Configuration**
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "HEAD"],
    "AllowedOrigins": ["*"],
    "ExposeHeaders": []
  }
]
```

## 🔧 **Development**

### **Standalone Development**
The app can run independently for development:
```bash
npm start
# Access at http://localhost:5000
```

### **Integration Testing**
Test with shell app:
1. Start feature app: `npm start`
2. Start shell app on different port
3. Shell app loads feature from `http://localhost:5000`

## 🎯 **Key Features**

### **Script Compatibility**
- Traditional JavaScript output (not ES modules)
- CORS-friendly for cross-origin loading
- No `import.meta` usage
- Compatible with CDN deployment

### **Module Federation**
- Exposes Angular modules dynamically
- Shared dependencies with shell app
- Runtime module resolution

### **Independent Deployment**
- Can be deployed separately from shell app
- Version management independent of host
- Scalable team development

## 🛠️ **Build Output Analysis**

### **Generated Files**
- `remoteEntry.js` (6.31 kB) - Module Federation entry
- `main.*.js` - Application code
- `polyfills.*.js` - Browser compatibility
- `*.js` chunks - Lazy-loaded modules

### **Optimization Features**
- Tree shaking enabled
- Chunk splitting for optimal loading
- Shared dependency deduplication
- Production-ready minification

## 🚀 **Production Checklist**

### **Pre-deployment**
- [ ] Build with `npm run build`
- [ ] Verify `remoteEntry.js` is script-compatible
- [ ] Test CORS headers
- [ ] Validate exposed module names

### **S3 Deployment**
- [ ] Upload all files from `dist/mfe1/`
- [ ] Set public read permissions
- [ ] Configure CORS policy
- [ ] Test remote loading from shell app

### **CloudFront**
- [ ] Create distribution
- [ ] Configure cache policies
- [ ] Enable compression
- [ ] Invalidate cache after updates

## 📚 **Integration with Shell App**

The shell app loads this feature using:
```typescript
loadRemoteModule({
  type: 'script',
  remoteName: 'mfe1',
  remoteEntry: 'https://your-cdn.com/mfe1/remoteEntry.js',
  exposedModule: './Module'
})
```

## 🛠️ **Troubleshooting**

### **Common Issues**
1. **CORS Errors**: Verify S3 CORS configuration
2. **Module Not Found**: Check exposed module path
3. **Script Errors**: Ensure script-compatible build

### **Debug Tools**
- Browser Network tab for loading issues
- Console for Module Federation errors
- S3 access logs for deployment verification