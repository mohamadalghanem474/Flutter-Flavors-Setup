# 🔹 Flutter Flavors Setup

## 🍏 iOS

### 1. Configurations

**Path:**  
`Project → Runner → Info → Configurations`

- Duplicate each existing configuration.  
- Rename them by adding the appropriate suffix:  
  - `-development`  
  - `-production`

---

### 2. Schemes

**Path:**  
`Product → Scheme → Manage Schemes`

1. Rename the **Runner Scheme** to `Prod`.  
2. Create a **new scheme** named `Production`.  
3. Edit each scheme’s **Build Configuration** to point to:  
   - `-development` for dev builds  
   - `-production` for release builds

---

### 3. Bundle Identifier

**Path:**  
`Targets → Runner → Build Settings → Packaging → Product Bundle Identifier`

- Edit the **Bundle Identifier** and add a suffix:  
  - `.production` or `.development` according to the flavor.

---

### 4. Product Name

**Path:**  
`Targets → Runner → Build Settings → Packaging → Product Name`

- Change the **Product Name**.  
- Add the `-development` suffix for the dev flavor only.

---

### 5. Info.plist

**Path:**  
`Targets → Runner → Info`

- **Bundle name:**  
  `$(PRODUCT_NAME)`
- **Bundle display name:**  
  `$(PRODUCT_NAME)`

---

## 🤖 Android

### 1. Enable Flavors in Gradle

Open `android/app/build.gradle.kts` or `build.gradle` and add the following inside the `android { ... }` block:

```kotlin
flavorDimensions += "default"

productFlavors {
    create("development") {
        applicationIdSuffix = ".dev"
        versionNameSuffix = "-dev"
        resValue("string", "app_name", "App Dev")
    }
    create("production") {
        resValue("string", "app_name", "App")
    }
}
