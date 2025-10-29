# 🌐 learning-hub

This repository acts as a **central hub** for my learning repositories, organized by category.  
Each project included in this repository is a **Git submodule**.

---

## 📂 Included repositories

| Repository | Description | Status |
|-------------|--------------|--------|
| [`learning-DAM`](https://github.com/maavcode/learning-DAM) | Going through the subjects of the second year of the higher degree DAM | 🟡 In progress |
| _(More repos coming soon...)_ |  |
---

## 🧭 Upcoming repositories

| Future repository | Planned content |
|--------------------|-----------------|
| `learning-php-basics` | Going through the official PHP docs with exercises for each section. |
| `learning-laravel-basics` | Introduction to Laravel: routes, controllers, models, views, and CRUD. |
| `learning-ts-basics` | Going through the official TypeScript docs and doing practical exercises. |
| _(More repos coming soon...)_ |  |
---

## ⚙️ Cloning the hub

### 🧩 Clone the entire hub with all submodules

> This downloads this repository **and all sub-repositories inside it**.

```bash
git clone --recurse-submodules https://github.com/<your-username>/learning-hub.git
```

If you already cloned it without submodules, initialize them with:

```bash
git submodule update --init --recursive
```

### 🧩 Initialize only one specific submodule
```bash
git submodule update --init --remote learning-php-basics
```
> This fetches and checks out the latest commit from the submodule’s default branch.
---

### 📥 Update all submodules to their latest versions

```bash
git submodule update --remote --merge
```

This syncs all submodules with their latest commits from their remote branches.

---

### 📦 Clone only one sub-repository (without the hub)

> If you only want to work with a specific submodule:

```bash
git clone https://github.com/maavcode/<repo-name>.git
```
---

## 🔄 Adding a new submodule

When you create a new repo and want to include it in this hub:

```bash
git submodule add https://github.com/maavcode/<new-repo>.git
git commit -m "Added new submodule: <new-repo>"
```

Then sync everything with:

```bash
git submodule update --init --recursive
```

---

✳️ **Author:** Mario Aguilar Avila
