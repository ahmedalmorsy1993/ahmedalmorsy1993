### Fullstack engineer · Nuxt and Vue in front, Laravel behind

I build web platforms: multi-tenant SaaS, fintech dashboards, and large e-commerce
storefronts that have to survive a penetration test. Seven years in, most of my work
is a Nuxt or React front end talking to a Laravel API.

Currently Fullstack Engineer at **Cayan**, building a multi-tenant SaaS product on
Nuxt 4 and Laravel.

Based in Mansoura, Egypt, working remotely.

---

## What I work on

**Multi-tenant SaaS.** Tenant isolation on a shared database with schema-based
separation, role-based access control, audit logging, and the admin and tenant
dashboards on top of it.

**Front end architecture.** Nuxt 3 and 4, Vue 3, React with Redux Toolkit,
TypeScript, Tailwind. Component and state patterns that hold up across a
dual-framework codebase, not just a greenfield one.

**Application security.** Fixing what enterprise penetration tests find: SQL
injection, stored XSS, broken authentication, CSRF. OWASP Top 10 remediation,
secure coding practice, and the compliance conversations that come with it.

**Fintech.** Merchant and admin portals for a Saudi payment platform: real-time
transaction monitoring, financial reconciliation, multi-role access, and UI aligned
with SAMA regulatory requirements.

---

## Selected work

### [Laravel Explain](https://github.com/ahmedalmorsy1993/laravel-explain)
A VS Code extension that explains Laravel on hover: what the method does, an example,
and a link to the docs page for the Laravel version your `composer.lock` actually
pins. 450+ entries across Eloquent, query builder, collections, migrations, routes,
validation rules and Blade directives, plus a fuzzy search command for the whole
reference. Entries are plain JavaScript objects, so contributing one takes a minute
and no build step. MIT licensed.

### [Multi-tenant Laravel on a single database](https://github.com/ahmedalmorsy1993/custom_laravel_multi_tenant_single_db)
A working reference for the tenancy model I use at work: a `Tenant` model, a
`BelongsToTenant` concern that scopes every query, tenant-scoped `Post` and `Comment`
models, and the migrations that set it up. Built on Laravel 13 and Livewire.

### Security remediation at Mall of the Emirates
Embedded consultant on the e-commerce platform behind one of the UAE's largest retail
destinations. I led remediation of the critical findings from enterprise penetration
tests across a Vue.js and Laravel codebase: SQL injection, stored XSS, broken
authentication and CSRF, working directly with the security architects and product
owners to make OWASP-aligned practice part of the team's normal review cycle. The
code is not public, but it is the work I learned the most from.

---

## Stack

| | |
|---|---|
| **Front end** | Vue 3 and 2, Nuxt 3 and 4, React (Hooks, Redux Toolkit), TypeScript, Tailwind CSS, Vuetify |
| **Back end** | Laravel, Node.js / Express, REST APIs, MySQL, MongoDB |
| **Testing** | Cypress (E2E), Jest, PHPUnit |
| **Platform** | Git and GitLab, CI/CD pipelines, Linux |

---

## Repositories worth a look

- **[laravel-explain](https://github.com/ahmedalmorsy1993/laravel-explain)**: VS Code extension, Laravel reference on hover, MIT.
- **[custom_laravel_multi_tenant_single_db](https://github.com/ahmedalmorsy1993/custom_laravel_multi_tenant_single_db)**: single-database multi-tenancy in Laravel 13 and Livewire.
- **[laravel-tenancy](https://github.com/ahmedalmorsy1993/laravel-tenancy)**: tenant scoping experiments with a `Tenantable` trait and tenant-context events, Laravel 12 and Livewire.
- **[shamsAlreda](https://github.com/ahmedalmorsy1993/shamsAlreda)**: React and TypeScript storefront with auth, cart, orders and Arabic/English i18n.
- **[ako-sayara](https://github.com/ahmedalmorsy1993/ako-sayara)**: Nuxt 3 car marketplace UI, TypeScript and Tailwind.
- **[nodejs-clean-architecture](https://github.com/ahmedalmorsy1993/nodejs-clean-architecture)**: TypeScript API in clean-architecture layers, Express, TypeORM, tsyringe.

---

## Elsewhere

[LinkedIn](https://www.linkedin.com/in/ahmedismail1993/) · [Email](mailto:ahmed.ismail.1627@gmail.com)
