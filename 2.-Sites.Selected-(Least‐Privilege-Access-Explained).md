# Why Use `Sites.Selected` (Least-Privilege Access Explained)

`Sites.Selected` is the **recommended permission model** when using Microsoft Graph API with SharePoint Online — but it is also one of the **most misunderstood**.

This page explains **why it exists**, **why it feels painful at first**, and **when you should (and should not) use it**.

---

## The Problem with Tenant-Wide Permissions

Many examples online use permissions like:

- `Sites.Read.All`
- `Sites.ReadWrite.All`

They work immediately — and that’s exactly the problem.

### What these permissions really mean

When you grant:

- `Sites.Read.All` → the app can read **every SharePoint site**
- `Sites.ReadWrite.All` → the app can **modify content across the entire tenant**

This includes:

- HR sites  
- Finance sites  
- Private team sites  
- Any site created in the future  

From a security perspective, this is **over-privileged by default**.

---

## What `Sites.Selected` Solves

`Sites.Selected` flips the model:

> **Consent does NOT grant access.**  
> **Access must be assigned explicitly per site.**

With `Sites.Selected`:

- The app has **zero access by default**
- Each SharePoint site must explicitly grant access
- Permissions are scoped **site by site**

This aligns with the **principle of least privilege**.

---

## Important Mental Model (Where Most People Get Stuck)

### With tenant-wide permissions
```
Consent = Access
```

### With `Sites.Selected`
```
Consent ≠ Access
Consent + Site Assignment = Access
```

If you remember only one thing from this page, remember this.

---

## How Access Is Granted with `Sites.Selected`

After granting `Sites.Selected` in Entra ID:

1. The application **still cannot access anything**
2. You must assign the app to a SharePoint site
3. You must assign a role

Available roles:

- **Read** – Read-only access to site content
- **Write** – Create, update, and delete content
- **Manage** – Manage lists, libraries, and permissions
- **Owner** – Full control of the site

This assignment can be done via:

- SharePoint Admin Center  
- Microsoft Graph API  
- PowerShell  

Until this step is completed, **all Graph requests will return 403**.

---

## Why Scripts “Stop Working” After Switching to `Sites.Selected`

This is the most common experience:

> “I changed permissions, and now everything returns 403.”

This is **expected behavior**.

Typical causes:

- App consented but not assigned to the site
- Assigned with **Read**, but the script tries to write
- Assigned to the wrong site (site ID mismatch)
- Using the wrong site collection (root vs subsite)

This friction is intentional — it prevents accidental overreach.

---

## When You SHOULD Use `Sites.Selected`

Use it when:

- Automating specific SharePoint sites
- Integrating line-of-business applications
- Building background or daemon services
- Working in regulated or security-sensitive environments
- Security reviews matter

In most enterprise scenarios, this **should be your default choice**.

---

## When You Might NOT Use It

`Sites.Selected` is not always ideal.

You may prefer tenant-wide permissions when:

- Prototyping or learning Graph
- Exploring endpoints
- You genuinely need tenant-wide access
- Speed matters more than isolation

Even then, consider switching to `Sites.Selected` before production.

---

## Common Misconceptions

**“Consent is broken”**  
No — access simply hasn’t been assigned yet.

**“Graph permissions don’t work”**  
They do — SharePoint access is an additional step.

**“This is unnecessarily complex”**  
It is intentionally strict to prevent data exposure.

---

## Recommended Approach

For real-world solutions:

1. Start development with tenant-wide permissions if needed  
2. Switch to `Sites.Selected` before production  
3. Document which sites the app can access  
4. Grant only the minimum role required  

This balances **developer productivity** and **security**.

---

## Final Thought

`Sites.Selected` feels inconvenient at first because it removes dangerous shortcuts.

That inconvenience is the point.

If your app only needs one site, it should not be able to read all of them.

That’s why `Sites.Selected` exists.
