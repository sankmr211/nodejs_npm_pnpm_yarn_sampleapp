# 🚀 **How to Install pnpm vs Yarn vs npm**

Your pc already comes with **npm** when you install Node.js from NodeSource or NVM.
So you mainly install **Yarn** and **pnpm** manually.

---
# ✅ **Pre required**
Node.js 16.10+ or later install. 

✅ I Tested in Node.js 20

# ✅ **1. Install npm**

npm comes with Node.js.

### **Option A: Install Node.js + npm (recommended - NodeSource)**

Check version:

```bash
node -v
npm -v
```

---

# ✅ **2. Install Yarn**

### **Option A: Install Yarn Classic (Recommended)**

```bash
sudo npm install --global yarn
```

Check version:

```bash
yarn --version
```

### **Option B: Install Yarn via Corepack (modern way)**

Corepack comes with Node.js 16.10+

Enable Yarn 1 or Yarn 3:

```bash
corepack enable
yarn --version
```

---

# ✅ **3. Install pnpm**

### **Install via corepack (recommended)**

Node.js 16.10+ supports pnpm directly:

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

Check version:

```bash
pnpm -v
```

---

# 📌 Summary (Commands)

| Tool     | Install Command                           | Notes                        |
| -------- | ----------------------------------------- | ---------------------------- |
| **npm**  | Comes with Node.js                        | No extra install needed      |
| **Yarn** | `sudo npm install -g yarn`                | Stable, widely used          |
| **pnpm** | `corepack prepare pnpm@latest --activate` | Fastest + best for monorepos |

---

# ⚡ Performance Comparison (Ubuntu)

| Feature      | npm    | Yarn     | pnpm                    |
| ------------ | ------ | -------- | ----------------------- |
| Speed        | ⭐⭐     | ⭐⭐⭐⭐     | ⭐⭐⭐⭐⭐ Fastest           |
| Disk Usage   | ❌ High | ⚠ Medium | ⭐ Lowest                |
| Cache        | OK     | Good     | Excellent               |
| Monorepo     | Good   | Great    | Best                    |
| Node Modules | Normal | Normal   | Virtual store → fastest |

---

# 🚀 **Yarn vs npm vs pnpm – Practical Comparison**

## **1. Speed**

| Manager  | Speed         | Why                                         |
| -------- | ------------- | ------------------------------------------- |
| **pnpm** | ⭐⭐⭐⭐⭐ Fastest | Uses hard links + content-addressable store |
| **Yarn** | ⭐⭐⭐⭐          | Parallel install + caching                  |
| **npm**  | ⭐⭐⭐           | Improved, but still slower                  |

---

## **2. Disk Space Usage**

| Manager  | Disk Usage |                               |
| -------- | ---------- | ----------------------------- |
| **pnpm** | ⭐ Lowest   | Packages stored once globally |
| Yarn     | Medium     |                               |
| npm      | High       |                               |

---

## **3. Monorepo Support**

| Manager  | Monorepo Strength |                             |
| -------- | ----------------- | --------------------------- |
| **pnpm** | ⭐⭐⭐⭐⭐ Best        | Used by Vite, Svelte, Astro |
| Yarn     | ⭐⭐⭐⭐ Excellent    | Yarn Workspaces             |
| npm      | ⭐⭐⭐ Good          | npm Workspaces              |

---

## **4. Stability & Reliability**

| Manager  | Notes                                                |
| -------- | ---------------------------------------------------- |
| **Yarn** | Consistent, fewer conflicts, stable                  |
| **npm**  | Improved but still sometimes messy with node_modules |
| **pnpm** | Very strict → catches errors early                   |

---

## **5. Commands Comparison**

| Action       | npm                   | Yarn                | pnpm                |
| ------------ | --------------------- | ------------------- | ------------------- |
| Install deps | `npm install`         | `yarn install`      | `pnpm install`      |
| Add package  | `npm install react`   | `yarn add react`    | `pnpm add react`    |
| Remove       | `npm uninstall react` | `yarn remove react` | `pnpm remove react` |
| Run script   | `npm run dev`         | `yarn dev`          | `pnpm dev`          |

---

# 🎯 **Which One You Should Use (Based on Project Type)**

## **✔️ For React / Next.js / Angular / Vue Projects**

👉 **Use pnpm** (best speed + smallest size)
If not comfortable with pnpm → **use Yarn**.

## **✔️ For Mobile Apps (React Native, Ionic, Angular with Capacitor)**

👉 **Use Yarn**
More stable dependency resolution than npm.

## **✔️ For Freelancing Projects (fast setup, fewer issues)**

👉 **Use Yarn**
Clients mostly use Yarn or npm.
pnpm is excellent but not used everywhere yet.

## **✔️ For Simple Node.js APIs**

👉 **npm** is enough
No need to install extra tools.

---

# 🏆 **Final Recommendation for You**

Since you’re:

* learning Angular
* doing freelancing
* building mobile apps

👉 **Yarn is the best choice for your workflow.**
Fast + stable + widely used + less dependency issues.

---

If you want, I can also:
📌 Show how to migrate your project from npm → Yarn
📌 Show Yarn commands you will use daily
📌 Help you install pnpm or compare all three in real code examples

Just tell me!



**Create 3 separate Node.js apps**, each using **different package managers**:

* **npm**
* **Yarn**
* **pnpm**

Here is the **clean, simple, copy-paste guide**.

---

# 🚀 **1. Create Node.js App using npm**

### ✅ Step 1: Create folder

```bash
mkdir node-npm
cd node-npm
```

### ✅ Step 2: Initialize project

```bash
npm init -y
```

### ✅ Step 3: Install Express

```bash
npm install express
```

### ✅ Step 4: Create `index.js`

```bash
touch index.js
```

Paste this:

```js
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Hello from npm project!");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Run app

```bash
node index.js
```

---

# 🚀 **2. Create Node.js App using Yarn**

### ✅ Step 1: Create folder

```bash
mkdir node-yarn
cd node-yarn
```

### ✅ Step 2: Initialize project

```bash
yarn init -y
```

### ✅ Step 3: Install Express

```bash
yarn add express
```

### ✅ Step 4: Install dependence

```bash
yarn install
```

### ✅ Step 5: Create `index.js`

```bash
touch index.js
```

Paste this:

```js
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Hello from Yarn project!");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Run app

```bash
node index.js
```

---

# 🚀 **3. Create Node.js App using pnpm**

### ✅ Step 1: Create folder

```bash
mkdir node-pnpm
cd node-pnpm
```

### ✅ Step 2: Initialize project

```bash
pnpm init
```

### Automatically creates `package.json`

### ✅ Step 3: Install Express

```bash
pnpm add express
```

### ✅ Step 4: Create `index.js`

```bash
touch index.js
```

Paste this:

```js
const express = require("express");
const app = express();

app.get("/", (req, res) => {
  res.send("Hello from pnpm project!");
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

### Run app

```bash
node index.js
```

---

# 🎯 **What you have now**

You created **3 Node.js apps**, one with each package manager:

```
node-npm   → npm install
node-yarn  → yarn add
node-pnpm  → pnpm add
```
