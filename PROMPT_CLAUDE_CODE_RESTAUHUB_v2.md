# PROMPT MAÎTRE v2 — RESTAUHUB
## Application de gestion tout-en-un pour la restauration française
### Document destiné à Claude Code — à coller intégralement comme premier message

---

> **INSTRUCTION ABSOLUE**
> Lis ce document EN ENTIER avant d'écrire la première ligne de code.
> Ne saute aucune section. Ne commence pas à coder avant d'avoir atteint la ligne "FIN DU PROMPT".
> Si une information semble manquer, relis le document avant de demander — elle est probablement déjà là.
> Toute fonctionnalité non terminée affiche un état "En cours de développement" plutôt que de planter.

---

## SECTION 0 — VISION ET OBJECTIF

### Problème résolu
Les restaurateurs français utilisent en moyenne 6 à 9 applications séparées qui ne communiquent pas entre elles : caisse (POS), réservation, livraison, stocks, RH, comptabilité, CRM. Cela génère :
- Des données fragmentées impossibles à croiser
- Un coût total de 340 à 500 €/mois d'abonnements cumulés
- Des commissions de livraison allant jusqu'à 30% du CA
- Une perte de propriété sur les données clients (captives chez TheFork, Uber Eats, etc.)
- Des risques de conformité NF525 et HCR difficiles à maîtriser

### Solution : RestauHub
Une PWA (Progressive Web App) tout-en-un avec une base de données centrale unique. Tous les modules partagent les mêmes données. L'IA peut croiser réservations, ventes et stocks parce qu'ils cohabitent dans le même système.

### Principes directeurs (non négociables)
1. **Zéro commission** sur les réservations directes et commandes en ligne propres
2. **Full ownership** des données clients — le restaurateur en est propriétaire absolu
3. **Mode hors-ligne natif** — la caisse fonctionne sans internet
4. **Conformité intégrée** — NF525 (caisse) et HCR (RH) vérifiés automatiquement
5. **Prix fixe prévisible** — abonnement à 200€/mois, pas de coût variable caché
6. **Interface 100% en français** — labels, messages d'erreur, dates, formats numériques
7. **Zéro bug bloquant** — tout état non implémenté affiche un placeholder, jamais une erreur

---

## SECTION 1 — STACK TECHNIQUE OBLIGATOIRE ET VERSIONS EXACTES

> Utilise EXACTEMENT ces packages et versions. Ne substitue pas sans raison explicite documentée dans le code.

### Frontend — `packages/client/`
```
react@18.3.1
react-dom@18.3.1
typescript@5.5.3
vite@5.3.4
@vitejs/plugin-react@4.3.1
vite-plugin-pwa@0.20.0        ← PWA + Service Worker
workbox-window@7.1.0

react-router-dom@6.26.0       ← routing SPA
zustand@4.5.4                 ← state management (stores par domaine)
@tanstack/react-query@5.51.1  ← data fetching + cache serveur
axios@1.7.3                   ← client HTTP (avec intercepteurs JWT)

tailwindcss@3.4.7
@tailwindcss/forms@0.5.7
postcss@8.4.40
autoprefixer@10.4.19

# shadcn/ui — installer via CLI : npx shadcn@latest init
# Composants shadcn à installer : button, card, dialog, dropdown-menu,
# form, input, label, select, separator, sheet, skeleton, table,
# tabs, toast, tooltip, badge, avatar, calendar, popover

lucide-react@0.414.0          ← icônes
react-hook-form@7.52.2        ← formulaires
zod@3.23.8                    ← validation (partagé avec backend)
date-fns@3.6.0                ← manipulation dates
date-fns/locale/fr            ← locale française

recharts@2.12.7               ← graphiques dashboard
@dnd-kit/core@6.1.0           ← drag & drop (planning, plan de salle)
@dnd-kit/sortable@8.0.0
react-hot-toast@2.4.1         ← notifications toast
```

### Backend — `packages/server/`
```
node@20.x (LTS)
express@5.0.0
typescript@5.5.3
tsx@4.16.2                    ← exécution TypeScript en dev (remplace ts-node)
tsup@8.2.4                    ← build production

better-sqlite3@11.1.1         ← driver SQLite synchrone (performant)
@types/better-sqlite3@7.6.11
drizzle-orm@0.33.0            ← ORM type-safe
drizzle-kit@0.24.0            ← migrations CLI

zod@3.23.8                    ← validation (même version que frontend)
jsonwebtoken@9.0.2            ← JWT
bcrypt@5.1.1                  ← hash passwords
@types/bcrypt@5.0.2

cors@2.8.5
helmet@7.1.0                  ← headers sécurité HTTP
express-rate-limit@7.4.0      ← rate limiting
morgan@1.10.0                 ← logging HTTP
dotenv@16.4.5                 ← variables d'environnement
node-cron@3.0.3               ← tâches planifiées (agrégation daily_stats)
nodemailer@6.9.14             ← envoi emails (optionnel)
```

### Package partagé — `packages/shared/`
```
typescript@5.5.3
zod@3.23.8
# Contient UNIQUEMENT : types TypeScript + schémas Zod
# Pas de dépendances runtime autres que zod
```

### Versions Node et npm requises
```
node >= 20.0.0
npm >= 10.0.0
```

---

## SECTION 2 — STRUCTURE COMPLÈTE DU PROJET

```
restauhub/
├── package.json                    ← racine monorepo (workspaces)
├── .npmrc                          ← legacy-peer-deps=true
├── .gitignore
├── .env.example
├── .env                            ← (gitignored, copié depuis .env.example)
├── README.md
│
├── data/                           ← (gitignored)
│   └── restauhub.db               ← base SQLite (créée automatiquement)
│
├── packages/
│   ├── shared/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts           ← exports barrel
│   │       ├── types/
│   │       │   ├── auth.ts
│   │       │   ├── restaurant.ts
│   │       │   ├── orders.ts
│   │       │   ├── reservations.ts
│   │       │   ├── customers.ts
│   │       │   ├── stock.ts
│   │       │   ├── employees.ts
│   │       │   └── reports.ts
│   │       └── schemas/           ← schémas Zod correspondants
│   │           ├── auth.ts
│   │           ├── orders.ts
│   │           ├── reservations.ts
│   │           ├── customers.ts
│   │           ├── stock.ts
│   │           └── employees.ts
│   │
│   ├── server/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── index.ts           ← point d'entrée Express
│   │       ├── app.ts             ← configuration Express (middlewares)
│   │       ├── db/
│   │       │   ├── connection.ts  ← singleton better-sqlite3
│   │       │   ├── schema.ts      ← schéma Drizzle complet
│   │       │   ├── migrate.ts     ← applique les migrations au démarrage
│   │       │   └── seed.ts        ← données de démonstration
│   │       ├── middleware/
│   │       │   ├── auth.ts        ← vérification JWT
│   │       │   ├── validate.ts    ← validation Zod middleware
│   │       │   ├── rateLimiter.ts
│   │       │   └── errorHandler.ts
│   │       ├── routes/
│   │       │   ├── index.ts       ← montage de toutes les routes
│   │       │   ├── auth.ts
│   │       │   ├── dashboard.ts
│   │       │   ├── products.ts
│   │       │   ├── categories.ts
│   │       │   ├── orders.ts
│   │       │   ├── pos.ts         ← journal NF525, rapport Z
│   │       │   ├── tables.ts
│   │       │   ├── reservations.ts
│   │       │   ├── onlineOrders.ts
│   │       │   ├── ingredients.ts
│   │       │   ├── stockMovements.ts
│   │       │   ├── recipes.ts
│   │       │   ├── suppliers.ts
│   │       │   ├── employees.ts
│   │       │   ├── shifts.ts
│   │       │   ├── timeRecords.ts
│   │       │   ├── customers.ts
│   │       │   ├── reports.ts
│   │       │   ├── restaurant.ts
│   │       │   └── public.ts      ← routes sans auth (widget, menu en ligne)
│   │       ├── services/
│   │       │   ├── journalService.ts    ← hash chaîné NF525
│   │       │   ├── stockService.ts     ← déstockage automatique
│   │       │   ├── forecastService.ts  ← prévisions IA
│   │       │   ├── hrService.ts        ← calculs HCR
│   │       │   ├── reportService.ts    ← agrégation daily_stats
│   │       │   ├── emailService.ts     ← nodemailer wrapper
│   │       │   └── encryptionService.ts← AES-256 pour données sensibles
│   │       ├── jobs/
│   │       │   └── nightlyAggregation.ts ← cron job 23h50 daily_stats
│   │       └── utils/
│   │           ├── formatters.ts  ← formatage FR (dates, devises)
│   │           └── logger.ts      ← wrapper morgan
│   │
│   └── client/
│       ├── package.json
│       ├── tsconfig.json
│       ├── tsconfig.app.json
│       ├── vite.config.ts
│       ├── tailwind.config.ts
│       ├── postcss.config.js
│       ├── index.html
│       ├── public/
│       │   ├── icon-192.png       ← icône PWA (générer un placeholder vert)
│       │   ├── icon-512.png
│       │   └── favicon.ico
│       └── src/
│           ├── main.tsx
│           ├── App.tsx            ← router principal + QueryClientProvider
│           ├── api/
│           │   └── client.ts      ← instance axios + intercepteurs JWT
│           ├── stores/            ← stores Zustand
│           │   ├── authStore.ts
│           │   ├── posStore.ts    ← panier + commandes en cours (persisted)
│           │   └── uiStore.ts     ← sidebar, modals, toasts
│           ├── hooks/
│           │   ├── useAuth.ts
│           │   ├── usePermissions.ts ← contrôle d'accès par rôle
│           │   └── useOfflineQueue.ts ← file synchronisation offline
│           ├── components/        ← composants globaux réutilisables
│           │   ├── layout/
│           │   │   ├── AppLayout.tsx
│           │   │   ├── Sidebar.tsx
│           │   │   ├── Header.tsx
│           │   │   └── MobileNav.tsx
│           │   └── ui/            ← composants shadcn + personnalisés
│           │       ├── PageHeader.tsx
│           │       ├── DataTable.tsx
│           │       ├── StatCard.tsx
│           │       ├── EmptyState.tsx
│           │       ├── LoadingSkeleton.tsx
│           │       ├── ConfirmDialog.tsx
│           │       ├── StatusBadge.tsx
│           │       └── AlertBanner.tsx
│           ├── modules/           ← un dossier par module métier
│           │   ├── dashboard/
│           │   │   ├── index.tsx
│           │   │   ├── components/
│           │   │   │   ├── RevenueChart.tsx
│           │   │   │   ├── SalesBreakdown.tsx
│           │   │   │   ├── TopProducts.tsx
│           │   │   │   ├── AlertsWidget.tsx
│           │   │   │   └── QuickStats.tsx
│           │   │   └── hooks/
│           │   │       └── useDashboard.ts
│           │   ├── pos/
│           │   │   ├── index.tsx
│           │   │   ├── components/
│           │   │   │   ├── ProductGrid.tsx
│           │   │   │   ├── OrderTicket.tsx
│           │   │   │   ├── PaymentModal.tsx
│           │   │   │   ├── OrderTabs.tsx
│           │   │   │   ├── ReceiptPrint.tsx
│           │   │   │   └── KitchenDisplay.tsx
│           │   │   └── hooks/
│           │   │       ├── usePos.ts
│           │   │       └── useOfflineOrders.ts
│           │   ├── reservations/
│           │   ├── onlineOrders/
│           │   ├── stock/
│           │   ├── hr/
│           │   ├── crm/
│           │   ├── reports/
│           │   └── settings/
│           ├── pages/             ← pages spéciales (sans layout principal)
│           │   ├── Login.tsx
│           │   ├── Kitchen.tsx    ← /kitchen (vue tablette)
│           │   ├── Clock.tsx      ← /clock (badgeage mobile)
│           │   ├── Widget.tsx     ← /widget/:id (iframe réservation)
│           │   └── OnlineMenu.tsx ← /order/:id (menu public)
│           └── lib/
│               ├── utils.ts       ← cn(), formatCurrency(), formatDate()
│               └── constants.ts   ← STATUS_COLORS, VAT_RATES, etc.
```

---

## SECTION 3 — SCHÉMA BASE DE DONNÉES COMPLET

> Fichier : `packages/server/src/db/schema.ts`
> Syntaxe Drizzle ORM avec better-sqlite3.
> Crée TOUTES les tables ci-dessous. Ajoute les index explicitement listés.

```typescript
import { sqliteTable, text, integer, real, uniqueIndex, index } from 'drizzle-orm/sqlite-core';
import { sql } from 'drizzle-orm';

// ─────────────────────────────────────────────
// RESTAURANTS
// ─────────────────────────────────────────────
export const restaurants = sqliteTable('restaurants', {
  id: text('id').primaryKey(),                        // UUID v4
  name: text('name').notNull(),
  siret: text('siret').notNull(),                     // 14 chiffres
  address: text('address').notNull(),
  city: text('city').notNull(),
  postalCode: text('postal_code').notNull(),
  phone: text('phone').notNull(),
  email: text('email').notNull(),
  defaultTaxRate: real('default_tax_rate').notNull().default(10),
  currency: text('currency').notNull().default('EUR'),
  logoUrl: text('logo_url'),
  timezone: text('timezone').notNull().default('Europe/Paris'),
  openingHours: text('opening_hours'),               // JSON stringifié
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
});

// ─────────────────────────────────────────────
// UTILISATEURS & AUTH
// ─────────────────────────────────────────────
export const users = sqliteTable('users', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  email: text('email').notNull(),
  passwordHash: text('password_hash').notNull(),
  role: text('role', { enum: ['owner', 'manager', 'staff'] }).notNull(),
  firstName: text('first_name').notNull(),
  lastName: text('last_name').notNull(),
  isActive: integer('is_active', { mode: 'boolean' }).notNull().default(true),
  lastLoginAt: text('last_login_at'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  emailUniqueIdx: uniqueIndex('users_email_unique').on(table.email),
  restaurantIdx: index('users_restaurant_idx').on(table.restaurantId),
}));

// ─────────────────────────────────────────────
// CATÉGORIES DE PRODUITS
// ─────────────────────────────────────────────
export const categories = sqliteTable('categories', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  name: text('name').notNull(),
  color: text('color').notNull().default('#1a6b4a'),  // hex
  icon: text('icon').notNull().default('utensils'),   // nom lucide-react
  sortOrder: integer('sort_order').notNull().default(0),
  isActive: integer('is_active', { mode: 'boolean' }).notNull().default(true),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('categories_restaurant_idx').on(table.restaurantId),
}));

// ─────────────────────────────────────────────
// PRODUITS (CARTE)
// ─────────────────────────────────────────────
export const products = sqliteTable('products', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  categoryId: text('category_id').references(() => categories.id),
  name: text('name').notNull(),
  description: text('description'),
  priceHt: real('price_ht').notNull(),                // prix HT en euros
  priceTtc: real('price_ttc').notNull(),              // prix TTC (calculé)
  vatRate: real('vat_rate').notNull().default(10),    // 5.5 | 10 | 20
  isAvailable: integer('is_available', { mode: 'boolean' }).notNull().default(true),
  imageUrl: text('image_url'),
  allergens: text('allergens'),                       // JSON stringifié ex: ["gluten","lactose"]
  sortOrder: integer('sort_order').notNull().default(0),
  isArchived: integer('is_archived', { mode: 'boolean' }).notNull().default(false),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('products_restaurant_idx').on(table.restaurantId),
  categoryIdx: index('products_category_idx').on(table.categoryId),
  availableIdx: index('products_available_idx').on(table.isAvailable),
}));

// ─────────────────────────────────────────────
// TABLES DU RESTAURANT
// ─────────────────────────────────────────────
export const tables = sqliteTable('restaurant_tables', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  name: text('name').notNull(),                       // ex: "T1", "Terrasse 3"
  capacity: integer('capacity').notNull(),
  section: text('section'),                           // ex: "Salle", "Terrasse", "Bar"
  status: text('status', { enum: ['available', 'occupied', 'reserved', 'cleaning'] }).notNull().default('available'),
  posX: integer('pos_x').notNull().default(0),       // coordonnée plan de salle (px)
  posY: integer('pos_y').notNull().default(0),
  isActive: integer('is_active', { mode: 'boolean' }).notNull().default(true),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('tables_restaurant_idx').on(table.restaurantId),
}));

// ─────────────────────────────────────────────
// CLIENTS (CRM)
// ─────────────────────────────────────────────
export const customers = sqliteTable('customers', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  firstName: text('first_name').notNull(),
  lastName: text('last_name').notNull(),
  email: text('email'),
  phone: text('phone'),
  birthDate: text('birth_date'),                      // YYYY-MM-DD
  totalVisits: integer('total_visits').notNull().default(0),
  totalSpent: real('total_spent').notNull().default(0),
  lastVisitAt: text('last_visit_at'),
  loyaltyPoints: integer('loyalty_points').notNull().default(0),
  preferences: text('preferences'),                  // JSON: { allergies, favoriteTable, etc. }
  notes: text('notes'),
  isVip: integer('is_vip', { mode: 'boolean' }).notNull().default(false),
  gdprConsentAt: text('gdpr_consent_at'),
  isDeleted: integer('is_deleted', { mode: 'boolean' }).notNull().default(false), // soft delete RGPD
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('customers_restaurant_idx').on(table.restaurantId),
  emailIdx: index('customers_email_idx').on(table.email),
  lastVisitIdx: index('customers_last_visit_idx').on(table.lastVisitAt),
}));

// ─────────────────────────────────────────────
// COMMANDES
// ─────────────────────────────────────────────
export const orders = sqliteTable('orders', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  orderNumber: text('order_number').notNull(),        // ex: "2024-001234"
  type: text('type', { enum: ['dine_in', 'takeaway', 'delivery', 'online'] }).notNull(),
  status: text('status', {
    enum: ['pending', 'in_progress', 'ready', 'served', 'paid', 'cancelled', 'refunded']
  }).notNull().default('pending'),
  tableId: text('table_id').references(() => tables.id),
  customerId: text('customer_id').references(() => customers.id),
  staffId: text('staff_id').references(() => users.id),
  subtotalHt: real('subtotal_ht').notNull().default(0),
  taxAmount: real('tax_amount').notNull().default(0),
  totalTtc: real('total_ttc').notNull().default(0),
  discountType: text('discount_type', { enum: ['percent', 'fixed'] }),
  discountValue: real('discount_value'),
  discountAmount: real('discount_amount').notNull().default(0),
  paymentMethod: text('payment_method', {
    enum: ['cash', 'card', 'check', 'ticket_resto', 'mixed', 'online']
  }),
  notes: text('notes'),
  deliveryAddress: text('delivery_address'),          // si type = delivery
  onlineTrackingToken: text('online_tracking_token'), // token public suivi
  source: text('source', { enum: ['pos', 'online', 'aggregator'] }).notNull().default('pos'),
  aggregatorName: text('aggregator_name'),            // 'uber_eats' | 'deliveroo'
  aggregatorCommission: real('aggregator_commission'), // montant commission
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  paidAt: text('paid_at'),
}, (table) => ({
  restaurantIdx: index('orders_restaurant_idx').on(table.restaurantId),
  statusIdx: index('orders_status_idx').on(table.status),
  createdAtIdx: index('orders_created_at_idx').on(table.createdAt),
  orderNumberIdx: uniqueIndex('orders_number_unique').on(table.restaurantId, table.orderNumber),
}));

// ─────────────────────────────────────────────
// ARTICLES DE COMMANDE
// ─────────────────────────────────────────────
export const orderItems = sqliteTable('order_items', {
  id: text('id').primaryKey(),
  orderId: text('order_id').notNull().references(() => orders.id, { onDelete: 'cascade' }),
  productId: text('product_id').references(() => products.id),
  productName: text('product_name').notNull(),        // snapshot au moment de la commande
  quantity: integer('quantity').notNull().default(1),
  unitPriceHt: real('unit_price_ht').notNull(),
  unitPriceTtc: real('unit_price_ttc').notNull(),
  vatRate: real('vat_rate').notNull(),
  subtotalTtc: real('subtotal_ttc').notNull(),
  status: text('status', { enum: ['pending', 'sent_to_kitchen', 'prepared', 'served', 'cancelled'] }).notNull().default('pending'),
  notes: text('notes'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  orderIdx: index('order_items_order_idx').on(table.orderId),
}));

// ─────────────────────────────────────────────
// JOURNAL DE CAISSE NF525 (IMMUABLE)
// RÈGLE CRITIQUE : jamais de UPDATE ou DELETE sur cette table
// Le middleware Express doit bloquer toute tentative
// ─────────────────────────────────────────────
export const cashJournal = sqliteTable('cash_journal', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  entryType: text('entry_type', {
    enum: ['sale', 'refund', 'void', 'open_day', 'close_day', 'z_report', 'correction']
  }).notNull(),
  orderId: text('order_id').references(() => orders.id),
  amount: real('amount').notNull(),                   // positif pour vente, négatif pour remboursement
  paymentMethod: text('payment_method'),
  operatorId: text('operator_id').notNull().references(() => users.id),
  fiscalDay: text('fiscal_day').notNull(),            // YYYY-MM-DD
  sequenceNumber: integer('sequence_number').notNull(), // numéro séquentiel par restaurant
  contentHash: text('content_hash').notNull(),        // SHA-256 du contenu de l'entrée
  chainHash: text('chain_hash').notNull(),            // SHA-256(contentHash + chainHash précédent)
  timestamp: text('timestamp').notNull(),             // ISO 8601 avec timezone
  metadata: text('metadata'),                        // JSON: détail des articles
}, (table) => ({
  restaurantIdx: index('journal_restaurant_idx').on(table.restaurantId),
  fiscalDayIdx: index('journal_fiscal_day_idx').on(table.fiscalDay),
  seqIdx: uniqueIndex('journal_sequence_unique').on(table.restaurantId, table.sequenceNumber),
}));

// ─────────────────────────────────────────────
// RÉSERVATIONS
// ─────────────────────────────────────────────
export const reservations = sqliteTable('reservations', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  customerId: text('customer_id').references(() => customers.id),
  // Données client snapshot (si client non enregistré)
  guestFirstName: text('guest_first_name'),
  guestLastName: text('guest_last_name'),
  guestEmail: text('guest_email'),
  guestPhone: text('guest_phone'),
  date: text('date').notNull(),                       // YYYY-MM-DD
  time: text('time').notNull(),                       // HH:MM
  duration: integer('duration').notNull().default(90), // minutes
  partySize: integer('party_size').notNull(),
  status: text('status', {
    enum: ['pending', 'confirmed', 'seated', 'completed', 'cancelled', 'no_show']
  }).notNull().default('pending'),
  tableId: text('table_id').references(() => tables.id),
  source: text('source', { enum: ['direct', 'phone', 'walk_in', 'widget', 'online'] }).notNull().default('phone'),
  specialRequests: text('special_requests'),
  internalNotes: text('internal_notes'),
  confirmationSentAt: text('confirmation_sent_at'),
  reminderSentAt: text('reminder_sent_at'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('reservations_restaurant_idx').on(table.restaurantId),
  dateIdx: index('reservations_date_idx').on(table.date),
  statusIdx: index('reservations_status_idx').on(table.status),
}));

// ─────────────────────────────────────────────
// FOURNISSEURS
// ─────────────────────────────────────────────
export const suppliers = sqliteTable('suppliers', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  name: text('name').notNull(),
  contactName: text('contact_name'),
  email: text('email'),
  phone: text('phone'),
  address: text('address'),
  paymentTerms: integer('payment_terms').default(30), // jours
  notes: text('notes'),
  isActive: integer('is_active', { mode: 'boolean' }).notNull().default(true),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('suppliers_restaurant_idx').on(table.restaurantId),
}));

// ─────────────────────────────────────────────
// INGRÉDIENTS / STOCKS
// ─────────────────────────────────────────────
export const ingredients = sqliteTable('ingredients', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  supplierId: text('supplier_id').references(() => suppliers.id),
  name: text('name').notNull(),
  category: text('category'),                        // ex: "viandes", "légumes", "boissons"
  unit: text('unit', { enum: ['kg', 'g', 'l', 'cl', 'ml', 'piece', 'portion'] }).notNull(),
  currentStock: real('current_stock').notNull().default(0),
  minStock: real('min_stock').notNull().default(0),  // seuil alerte
  idealStock: real('ideal_stock').notNull().default(0), // stock cible
  unitCost: real('unit_cost').notNull().default(0),  // coût d'achat par unité
  lastRestockedAt: text('last_restocked_at'),
  isArchived: integer('is_archived', { mode: 'boolean' }).notNull().default(false),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('ingredients_restaurant_idx').on(table.restaurantId),
  stockAlertIdx: index('ingredients_stock_alert_idx').on(table.currentStock, table.minStock),
}));

// ─────────────────────────────────────────────
// MOUVEMENTS DE STOCK
// ─────────────────────────────────────────────
export const stockMovements = sqliteTable('stock_movements', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  ingredientId: text('ingredient_id').notNull().references(() => ingredients.id),
  type: text('type', {
    enum: ['purchase', 'consumption', 'waste', 'adjustment', 'inventory', 'return']
  }).notNull(),
  quantity: real('quantity').notNull(),               // positif = entrée, négatif = sortie
  unitCost: real('unit_cost'),                       // coût unitaire au moment du mouvement
  totalCost: real('total_cost'),
  reference: text('reference'),                      // numéro BL, numéro de commande, etc.
  orderId: text('order_id').references(() => orders.id), // si consumption lié à une commande
  operatorId: text('operator_id').references(() => users.id),
  notes: text('notes'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('stock_movements_restaurant_idx').on(table.restaurantId),
  ingredientIdx: index('stock_movements_ingredient_idx').on(table.ingredientId),
  createdAtIdx: index('stock_movements_created_at_idx').on(table.createdAt),
}));

// ─────────────────────────────────────────────
// RECETTES (food costing)
// ─────────────────────────────────────────────
export const recipes = sqliteTable('recipes', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  productId: text('product_id').notNull().references(() => products.id),
  name: text('name').notNull(),
  yield: real('yield').notNull().default(1),         // rendement (1 = 1 portion)
  notes: text('notes'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  productIdx: uniqueIndex('recipes_product_unique').on(table.productId),
}));

export const recipeIngredients = sqliteTable('recipe_ingredients', {
  id: text('id').primaryKey(),
  recipeId: text('recipe_id').notNull().references(() => recipes.id, { onDelete: 'cascade' }),
  ingredientId: text('ingredient_id').notNull().references(() => ingredients.id),
  quantity: real('quantity').notNull(),               // quantité dans l'unité de l'ingrédient
  notes: text('notes'),
}, (table) => ({
  recipeIdx: index('recipe_ingredients_recipe_idx').on(table.recipeId),
}));

// ─────────────────────────────────────────────
// EMPLOYÉS
// ─────────────────────────────────────────────
export const employees = sqliteTable('employees', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  userId: text('user_id').references(() => users.id), // lien optionnel avec compte utilisateur
  firstName: text('first_name').notNull(),
  lastName: text('last_name').notNull(),
  role: text('role').notNull(),                      // ex: "Chef de partie", "Serveur", "Plongeur"
  contractType: text('contract_type', {
    enum: ['cdi', 'cdd', 'extra', 'apprenti', 'stage']
  }).notNull(),
  hoursPerWeek: real('hours_per_week').notNull().default(35),
  hourlyRate: real('hourly_rate').notNull(),
  startDate: text('start_date').notNull(),           // YYYY-MM-DD
  endDate: text('end_date'),                         // YYYY-MM-DD (CDD/stage)
  phone: text('phone'),
  email: text('email'),
  // Données sensibles chiffrées AES-256
  socialSecurityNumber: text('social_security_number'), // chiffré
  iban: text('iban'),                                // chiffré
  paidLeaveDays: real('paid_leave_days').notNull().default(0), // compteur congés
  isActive: integer('is_active', { mode: 'boolean' }).notNull().default(true),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('employees_restaurant_idx').on(table.restaurantId),
}));

// ─────────────────────────────────────────────
// SHIFTS (PLANNINGS)
// ─────────────────────────────────────────────
export const shifts = sqliteTable('shifts', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  employeeId: text('employee_id').notNull().references(() => employees.id),
  date: text('date').notNull(),                      // YYYY-MM-DD
  startTime: text('start_time').notNull(),            // HH:MM
  endTime: text('end_time').notNull(),                // HH:MM
  breakDuration: integer('break_duration').notNull().default(0), // minutes
  plannedHours: real('planned_hours').notNull(),
  status: text('status', {
    enum: ['planned', 'in_progress', 'completed', 'absent', 'late']
  }).notNull().default('planned'),
  notes: text('notes'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('shifts_restaurant_idx').on(table.restaurantId),
  employeeIdx: index('shifts_employee_idx').on(table.employeeId),
  dateIdx: index('shifts_date_idx').on(table.date),
}));

// ─────────────────────────────────────────────
// POINTAGES (BADGEAGE)
// ─────────────────────────────────────────────
export const timeRecords = sqliteTable('time_records', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  employeeId: text('employee_id').notNull().references(() => employees.id),
  shiftId: text('shift_id').references(() => shifts.id),
  clockIn: text('clock_in').notNull(),               // ISO 8601
  clockOut: text('clock_out'),                       // null si encore pointé
  breakDuration: integer('break_duration').notNull().default(0), // minutes
  totalHours: real('total_hours'),                   // calculé au clock_out
  overtimeHours: real('overtime_hours').notNull().default(0),
  notes: text('notes'),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  restaurantIdx: index('time_records_restaurant_idx').on(table.restaurantId),
  employeeIdx: index('time_records_employee_idx').on(table.employeeId),
  clockInIdx: index('time_records_clock_in_idx').on(table.clockIn),
}));

// ─────────────────────────────────────────────
// STATISTIQUES QUOTIDIENNES (TABLE DE FAITS)
// Recalculée chaque nuit par le cron job
// ─────────────────────────────────────────────
export const dailyStats = sqliteTable('daily_stats', {
  id: text('id').primaryKey(),
  restaurantId: text('restaurant_id').notNull().references(() => restaurants.id),
  date: text('date').notNull(),                      // YYYY-MM-DD
  totalRevenueTtc: real('total_revenue_ttc').notNull().default(0),
  totalRevenueHt: real('total_revenue_ht').notNull().default(0),
  totalOrders: integer('total_orders').notNull().default(0),
  averageTicket: real('average_ticket').notNull().default(0),
  dineInRevenue: real('dine_in_revenue').notNull().default(0),
  takeawayRevenue: real('takeaway_revenue').notNull().default(0),
  deliveryRevenue: real('delivery_revenue').notNull().default(0),
  onlineRevenue: real('online_revenue').notNull().default(0),
  coversServed: integer('covers_served').notNull().default(0),
  laborCost: real('labor_cost').notNull().default(0),
  foodCost: real('food_cost').notNull().default(0),
  grossMargin: real('gross_margin').notNull().default(0),
  cashPayments: real('cash_payments').notNull().default(0),
  cardPayments: real('card_payments').notNull().default(0),
  topProductId: text('top_product_id').references(() => products.id),
  topProductQuantity: integer('top_product_quantity').notNull().default(0),
  createdAt: text('created_at').notNull().default(sql`CURRENT_TIMESTAMP`),
  updatedAt: text('updated_at').notNull().default(sql`CURRENT_TIMESTAMP`),
}, (table) => ({
  dateRestaurantIdx: uniqueIndex('daily_stats_date_unique').on(table.restaurantId, table.date),
}));
```

---

## SECTION 4 — CONFIGURATION COMPLÈTE DES FICHIERS

### `package.json` racine
```json
{
  "name": "restauhub",
  "version": "1.0.0",
  "private": true,
  "workspaces": ["packages/*"],
  "scripts": {
    "dev": "concurrently -n server,client -c cyan,green \"npm run dev -w @restauhub/server\" \"npm run dev -w @restauhub/client\"",
    "build": "npm run build -w @restauhub/shared && npm run build -w @restauhub/server && npm run build -w @restauhub/client",
    "db:migrate": "npm run db:migrate -w @restauhub/server",
    "db:seed": "npm run db:seed -w @restauhub/server",
    "db:reset": "npm run db:reset -w @restauhub/server",
    "lint": "eslint packages/*/src --ext .ts,.tsx",
    "typecheck": "tsc -b packages/shared packages/server packages/client",
    "test": "vitest run"
  },
  "devDependencies": {
    "concurrently": "^8.2.2",
    "typescript": "^5.5.3",
    "eslint": "^9.8.0",
    "vitest": "^2.0.5"
  }
}
```

### `.npmrc` racine
```
legacy-peer-deps=true
```

### `packages/server/package.json`
```json
{
  "name": "@restauhub/server",
  "version": "1.0.0",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsup src/index.ts --format cjs --dts --out-dir dist",
    "start": "node dist/index.js",
    "db:migrate": "drizzle-kit migrate",
    "db:seed": "tsx src/db/seed.ts",
    "db:reset": "rimraf ../../data/restauhub.db && npm run db:migrate && npm run db:seed",
    "db:studio": "drizzle-kit studio"
  },
  "dependencies": {
    "@restauhub/shared": "*",
    "express": "^5.0.0",
    "better-sqlite3": "^11.1.1",
    "drizzle-orm": "^0.33.0",
    "zod": "^3.23.8",
    "jsonwebtoken": "^9.0.2",
    "bcrypt": "^5.1.1",
    "cors": "^2.8.5",
    "helmet": "^7.1.0",
    "express-rate-limit": "^7.4.0",
    "morgan": "^1.10.0",
    "dotenv": "^16.4.5",
    "node-cron": "^3.0.3",
    "nodemailer": "^6.9.14",
    "uuid": "^10.0.0"
  },
  "devDependencies": {
    "@types/express": "^5.0.0",
    "@types/better-sqlite3": "^7.6.11",
    "@types/jsonwebtoken": "^9.0.6",
    "@types/bcrypt": "^5.0.2",
    "@types/cors": "^2.8.17",
    "@types/morgan": "^1.9.9",
    "@types/nodemailer": "^6.4.15",
    "@types/uuid": "^10.0.0",
    "@types/node": "^20.14.0",
    "drizzle-kit": "^0.24.0",
    "tsx": "^4.16.2",
    "tsup": "^8.2.4",
    "rimraf": "^6.0.1",
    "typescript": "^5.5.3"
  }
}
```

### `packages/client/package.json`
```json
{
  "name": "@restauhub/client",
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext .ts,.tsx"
  },
  "dependencies": {
    "@restauhub/shared": "*",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.26.0",
    "zustand": "^4.5.4",
    "@tanstack/react-query": "^5.51.1",
    "axios": "^1.7.3",
    "tailwindcss": "^3.4.7",
    "@tailwindcss/forms": "^0.5.7",
    "lucide-react": "^0.414.0",
    "react-hook-form": "^7.52.2",
    "zod": "^3.23.8",
    "@hookform/resolvers": "^3.9.0",
    "date-fns": "^3.6.0",
    "recharts": "^2.12.7",
    "@dnd-kit/core": "^6.1.0",
    "@dnd-kit/sortable": "^8.0.0",
    "@dnd-kit/utilities": "^3.2.2",
    "react-hot-toast": "^2.4.1",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.4.0"
  },
  "devDependencies": {
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.1",
    "vite": "^5.3.4",
    "vite-plugin-pwa": "^0.20.0",
    "workbox-window": "^7.1.0",
    "postcss": "^8.4.40",
    "autoprefixer": "^10.4.19",
    "typescript": "^5.5.3"
  }
}
```

### `packages/shared/package.json`
```json
{
  "name": "@restauhub/shared",
  "version": "1.0.0",
  "main": "src/index.ts",
  "types": "src/index.ts",
  "dependencies": {
    "zod": "^3.23.8"
  },
  "devDependencies": {
    "typescript": "^5.5.3"
  }
}
```

### `.env.example`
```bash
# ── SERVEUR ───────────────────────────────────
PORT=3001
NODE_ENV=development
DATABASE_PATH=./data/restauhub.db

# ── AUTH ─────────────────────────────────────
# Générer avec : node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
JWT_SECRET=CHANGE_THIS_TO_A_RANDOM_64_CHAR_HEX_STRING_IN_PRODUCTION
JWT_EXPIRES_IN=8h
JWT_REFRESH_WINDOW_MINUTES=30

# ── CHIFFREMENT DONNÉES SENSIBLES ─────────────
# Générer avec : node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
ENCRYPTION_KEY=CHANGE_THIS_TO_A_RANDOM_32_BYTE_HEX_STRING_IN_PRODUCTION
ENCRYPTION_IV=CHANGE_THIS_TO_A_RANDOM_16_BYTE_HEX_STRING_IN_PRODUCTION

# ── EMAIL (optionnel — si vide, les emails sont loggués en console) ──
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=
SMTP_FROM=noreply@restauhub.fr

# ── CLIENT ────────────────────────────────────
VITE_API_BASE_URL=http://localhost:3001
VITE_APP_NAME=RestauHub
```

### `vite.config.ts`
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { VitePWA } from 'vite-plugin-pwa';
import path from 'path';

export default defineConfig({
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@shared': path.resolve(__dirname, '../shared/src'),
    },
  },
  plugins: [
    react(),
    VitePWA({
      registerType: 'autoUpdate',
      includeAssets: ['favicon.ico', 'icon-192.png', 'icon-512.png'],
      workbox: {
        globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'],
        runtimeCaching: [
          {
            urlPattern: /^http:\/\/localhost:3001\/api\/products/,
            handler: 'CacheFirst',
            options: {
              cacheName: 'products-cache',
              expiration: { maxAgeSeconds: 3600, maxEntries: 200 },
            },
          },
          {
            urlPattern: /^http:\/\/localhost:3001\/api\/categories/,
            handler: 'CacheFirst',
            options: { cacheName: 'categories-cache', expiration: { maxAgeSeconds: 7200 } },
          },
        ],
        // Routes qui doivent fonctionner offline
        navigateFallback: '/index.html',
        navigateFallbackDenylist: [/^\/api\//],
      },
      manifest: {
        name: 'RestauHub — Gestion restaurant',
        short_name: 'RestauHub',
        description: 'Application de gestion tout-en-un pour la restauration',
        theme_color: '#1a6b4a',
        background_color: '#f8fafc',
        display: 'standalone',
        orientation: 'any',
        scope: '/',
        start_url: '/',
        icons: [
          { src: '/icon-192.png', sizes: '192x192', type: 'image/png' },
          { src: '/icon-512.png', sizes: '512x512', type: 'image/png', purpose: 'any maskable' },
        ],
        shortcuts: [
          { name: 'Caisse', url: '/pos', icons: [{ src: '/icon-192.png', sizes: '192x192' }] },
          { name: 'Réservations', url: '/reservations', icons: [{ src: '/icon-192.png', sizes: '192x192' }] },
        ],
      },
    }),
  ],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:3001',
        changeOrigin: true,
      },
    },
  },
});
```

### `tailwind.config.ts`
```typescript
import type { Config } from 'tailwindcss';
import forms from '@tailwindcss/forms';

const config: Config = {
  content: ['./index.html', './src/**/*.{ts,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#f0fdf4',
          100: '#dcfce7',
          200: '#bbf7d0',
          300: '#86efac',
          400: '#4ade80',
          500: '#22c55e',
          600: '#16a34a',
          700: '#15803d',
          800: '#166534',
          900: '#14532d',
          DEFAULT: '#1a6b4a',
          dark: '#0f4030',
          light: '#e8f5ee',
        },
        secondary: {
          DEFAULT: '#f97316',
          light: '#fff7ed',
          dark: '#c2410c',
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
  plugins: [forms],
};

export default config;
```

### `drizzle.config.ts` (dans `packages/server/`)
```typescript
import { defineConfig } from 'drizzle-kit';
import dotenv from 'dotenv';
dotenv.config({ path: '../../.env' });

export default defineConfig({
  schema: './src/db/schema.ts',
  out: './src/db/migrations',
  dialect: 'sqlite',
  dbCredentials: {
    url: process.env.DATABASE_PATH ?? './data/restauhub.db',
  },
  verbose: true,
  strict: true,
});
```

### `tsconfig.json` (racine, pour les références de projet)
```json
{
  "files": [],
  "references": [
    { "path": "./packages/shared" },
    { "path": "./packages/server" },
    { "path": "./packages/client" }
  ]
}
```

### `tsconfig.json` pour chaque package (serveur et shared)
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "outDir": "dist",
    "rootDir": "src",
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### `tsconfig.app.json` pour le client (Vite)
```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "jsx": "react-jsx",
    "jsxImportSource": "react",
    "paths": {
      "@/*": ["./src/*"],
      "@shared/*": ["../shared/src/*"]
    },
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

---

## SECTION 5 — PATTERNS DE CODE OBLIGATOIRES

### 5.1 — Client HTTP Axios avec intercepteurs JWT
```typescript
// packages/client/src/api/client.ts
import axios from 'axios';
import { useAuthStore } from '@/stores/authStore';

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL ?? 'http://localhost:3001',
  timeout: 15_000,
  headers: { 'Content-Type': 'application/json' },
});

// Injecte le token JWT dans chaque requête
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Gère l'expiration du token
api.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      useAuthStore.getState().logout();
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

### 5.2 — Store Zustand Auth (avec persistance)
```typescript
// packages/client/src/stores/authStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { User } from '@shared/types/auth';

interface AuthState {
  token: string | null;
  user: User | null;
  isAuthenticated: boolean;
  login: (token: string, user: User) => void;
  logout: () => void;
  updateUser: (user: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      token: null,
      user: null,
      isAuthenticated: false,
      login: (token, user) => set({ token, user, isAuthenticated: true }),
      logout: () => set({ token: null, user: null, isAuthenticated: false }),
      updateUser: (partial) =>
        set((state) => ({
          user: state.user ? { ...state.user, ...partial } : null,
        })),
    }),
    {
      name: 'restauhub-auth',
      partialize: (state) => ({ token: state.token, user: state.user }),
    }
  )
);
```

### 5.3 — Store Zustand POS (panier + commandes en cours, persisted)
```typescript
// packages/client/src/stores/posStore.ts
// Ce store persiste les commandes en cours pour le mode hors-ligne
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { Product } from '@shared/types/orders';

interface CartItem {
  productId: string;
  name: string;
  quantity: number;
  unitPriceTtc: number;
  vatRate: number;
  notes?: string;
}

interface ActiveOrder {
  id: string;          // UUID local (préfixé 'local-' si offline)
  label: string;       // ex: "Table 3" ou "Emporter"
  type: 'dine_in' | 'takeaway' | 'delivery' | 'online';
  tableId?: string;
  items: CartItem[];
  discount?: { type: 'percent' | 'fixed'; value: number };
  isSynced: boolean;   // false = créé offline, pas encore envoyé au serveur
}

interface PosState {
  activeOrders: ActiveOrder[];  // tickets ouverts simultanément
  currentOrderId: string | null;
  offlineQueue: ActiveOrder[];  // commandes à synchroniser
  addOrder: (order: Omit<ActiveOrder, 'items' | 'isSynced'>) => void;
  removeOrder: (id: string) => void;
  setCurrentOrder: (id: string) => void;
  addItem: (orderId: string, item: CartItem) => void;
  updateItemQuantity: (orderId: string, productId: string, quantity: number) => void;
  removeItem: (orderId: string, productId: string) => void;
  setDiscount: (orderId: string, discount: ActiveOrder['discount']) => void;
  clearOrder: (orderId: string) => void;
  addToOfflineQueue: (order: ActiveOrder) => void;
  removeFromOfflineQueue: (id: string) => void;
}

export const usePosStore = create<PosState>()(
  persist(
    (set) => ({
      activeOrders: [],
      currentOrderId: null,
      offlineQueue: [],
      // ... implémentation des actions
    }),
    { name: 'restauhub-pos' }
  )
);
```

### 5.4 — Format de réponse API (UNIFORME — tous les endpoints)
```typescript
// packages/server/src/utils/response.ts
import { Response } from 'express';

export const sendSuccess = <T>(res: Response, data: T, status = 200) => {
  res.status(status).json({ success: true, data });
};

export const sendError = (
  res: Response,
  code: string,
  message: string,
  status = 400,
  details?: unknown
) => {
  res.status(status).json({ success: false, error: { code, message, details } });
};

// Types partagés dans packages/shared/src/types/api.ts
export type ApiSuccess<T> = { success: true; data: T };
export type ApiError = {
  success: false;
  error: { code: string; message: string; details?: unknown };
};
export type ApiResponse<T> = ApiSuccess<T> | ApiError;

// Codes d'erreur standardisés
export const ERROR_CODES = {
  VALIDATION_ERROR: 'VALIDATION_ERROR',
  NOT_FOUND: 'NOT_FOUND',
  UNAUTHORIZED: 'UNAUTHORIZED',
  FORBIDDEN: 'FORBIDDEN',
  CONFLICT: 'CONFLICT',
  INTERNAL_ERROR: 'INTERNAL_ERROR',
  OFFLINE_CONFLICT: 'OFFLINE_CONFLICT',
} as const;
```

### 5.5 — Middleware de validation Zod (Express)
```typescript
// packages/server/src/middleware/validate.ts
import { Request, Response, NextFunction } from 'express';
import { ZodSchema, ZodError } from 'zod';
import { sendError } from '../utils/response';

type Target = 'body' | 'query' | 'params';

export const validate = (schema: ZodSchema, target: Target = 'body') =>
  (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req[target]);
    if (!result.success) {
      return sendError(
        res,
        'VALIDATION_ERROR',
        'Données invalides.',
        400,
        result.error.flatten().fieldErrors
      );
    }
    req[target] = result.data;
    next();
  };
```

### 5.6 — Hook React Query générique
```typescript
// Pattern à suivre pour tous les hooks de données
// packages/client/src/modules/[module]/hooks/use[Entity].ts

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { api } from '@/api/client';
import toast from 'react-hot-toast';
import type { Product, CreateProductInput } from '@shared/types/orders';

export const useProducts = (categoryId?: string) => {
  const queryClient = useQueryClient();

  const { data: products = [], isLoading, error } = useQuery({
    queryKey: ['products', categoryId],
    queryFn: async () => {
      const res = await api.get<{ success: true; data: Product[] }>(
        '/api/products',
        { params: { categoryId, available: true } }
      );
      return res.data.data;
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
  });

  const createProduct = useMutation({
    mutationFn: async (input: CreateProductInput) => {
      const res = await api.post<{ success: true; data: Product }>('/api/products', input);
      return res.data.data;
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
      toast.success('Produit créé avec succès');
    },
    onError: () => {
      toast.error('Impossible de créer le produit');
    },
  });

  return { products, isLoading, error, createProduct };
};
```

### 5.7 — Service Journal NF525 (hash chaîné)
```typescript
// packages/server/src/services/journalService.ts
import crypto from 'crypto';
import { db } from '../db/connection';
import { cashJournal } from '../db/schema';
import { eq, desc } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';

interface JournalEntry {
  restaurantId: string;
  entryType: 'sale' | 'refund' | 'void' | 'open_day' | 'close_day' | 'z_report';
  orderId?: string;
  amount: number;
  paymentMethod?: string;
  operatorId: string;
  fiscalDay: string;
  metadata?: Record<string, unknown>;
}

export class JournalService {
  private static computeContentHash(entry: JournalEntry, sequenceNumber: number): string {
    const content = JSON.stringify({
      restaurantId: entry.restaurantId,
      entryType: entry.entryType,
      amount: entry.amount,
      operatorId: entry.operatorId,
      fiscalDay: entry.fiscalDay,
      sequenceNumber,
      timestamp: new Date().toISOString(),
    });
    return crypto.createHash('sha256').update(content).digest('hex');
  }

  static async addEntry(entry: JournalEntry): Promise<void> {
    // Récupère le dernier hash de la chaîne
    const lastEntry = db
      .select({ chainHash: cashJournal.chainHash, sequenceNumber: cashJournal.sequenceNumber })
      .from(cashJournal)
      .where(eq(cashJournal.restaurantId, entry.restaurantId))
      .orderBy(desc(cashJournal.sequenceNumber))
      .limit(1)
      .get();

    const sequenceNumber = (lastEntry?.sequenceNumber ?? 0) + 1;
    const previousHash = lastEntry?.chainHash ?? '0000000000000000000000000000000000000000000000000000000000000000';
    const contentHash = this.computeContentHash(entry, sequenceNumber);
    const chainHash = crypto
      .createHash('sha256')
      .update(contentHash + previousHash)
      .digest('hex');

    db.insert(cashJournal).values({
      id: uuidv4(),
      ...entry,
      sequenceNumber,
      contentHash,
      chainHash,
      timestamp: new Date().toISOString(),
      metadata: entry.metadata ? JSON.stringify(entry.metadata) : null,
    }).run();
  }

  static async verifyChain(restaurantId: string): Promise<{ valid: boolean; brokenAt?: number }> {
    const entries = db
      .select()
      .from(cashJournal)
      .where(eq(cashJournal.restaurantId, restaurantId))
      .orderBy(cashJournal.sequenceNumber)
      .all();

    let previousHash = '0000000000000000000000000000000000000000000000000000000000000000';
    for (const entry of entries) {
      const expectedChainHash = crypto
        .createHash('sha256')
        .update(entry.contentHash + previousHash)
        .digest('hex');
      if (expectedChainHash !== entry.chainHash) {
        return { valid: false, brokenAt: entry.sequenceNumber };
      }
      previousHash = entry.chainHash;
    }
    return { valid: true };
  }
}
```

### 5.8 — Service de chiffrement AES-256
```typescript
// packages/server/src/services/encryptionService.ts
import crypto from 'crypto';

const ALGORITHM = 'aes-256-cbc';
const KEY = Buffer.from(process.env.ENCRYPTION_KEY ?? '', 'hex');
const IV = Buffer.from(process.env.ENCRYPTION_IV ?? '', 'hex');

export const encrypt = (text: string): string => {
  const cipher = crypto.createCipheriv(ALGORITHM, KEY, IV);
  return Buffer.concat([cipher.update(text, 'utf8'), cipher.final()]).toString('hex');
};

export const decrypt = (encryptedHex: string): string => {
  const decipher = crypto.createDecipheriv(ALGORITHM, KEY, IV);
  return Buffer.concat([
    decipher.update(Buffer.from(encryptedHex, 'hex')),
    decipher.final(),
  ]).toString('utf8');
};
```

### 5.9 — Service de déstockage automatique
```typescript
// packages/server/src/services/stockService.ts
// Appelé après chaque paiement de commande
import { db } from '../db/connection';
import { recipes, recipeIngredients, ingredients, stockMovements, orders, orderItems } from '../db/schema';
import { eq, and } from 'drizzle-orm';
import { v4 as uuidv4 } from 'uuid';

export async function decrementStockForOrder(orderId: string, operatorId: string): Promise<void> {
  const items = db
    .select({
      productId: orderItems.productId,
      quantity: orderItems.quantity,
    })
    .from(orderItems)
    .where(eq(orderItems.orderId, orderId))
    .all();

  for (const item of items) {
    if (!item.productId) continue;

    const recipe = db
      .select()
      .from(recipes)
      .where(eq(recipes.productId, item.productId))
      .get();

    if (!recipe) {
      console.warn(`[STOCK] Pas de recette pour le produit ${item.productId} — stock non décrémenté`);
      continue;
    }

    const recipeIng = db
      .select()
      .from(recipeIngredients)
      .where(eq(recipeIngredients.recipeId, recipe.id))
      .all();

    for (const ri of recipeIng) {
      const consumed = ri.quantity * item.quantity * recipe.yield;

      // Décrémente le stock
      db.update(ingredients)
        .set({
          currentStock: db
            .select({ v: ingredients.currentStock })
            .from(ingredients)
            .where(eq(ingredients.id, ri.ingredientId))
            .get()!.v - consumed,
          updatedAt: new Date().toISOString(),
        })
        .where(eq(ingredients.id, ri.ingredientId))
        .run();

      // Enregistre le mouvement
      db.insert(stockMovements).values({
        id: uuidv4(),
        restaurantId: db.select({ r: orders.restaurantId }).from(orders).where(eq(orders.id, orderId)).get()!.r,
        ingredientId: ri.ingredientId,
        type: 'consumption',
        quantity: -consumed,
        orderId,
        operatorId,
        notes: `Consommation automatique — commande ${orderId}`,
        createdAt: new Date().toISOString(),
      }).run();
    }
  }
}
```

---

## SECTION 6 — MODULES DÉTAILLÉS (ROUTES API + INTERFACE)

### MODULE 0 — Auth & Layout

**Routes API :**
```
POST /api/auth/login
  body: { email: string, password: string }
  → { token: string, user: User, expiresAt: string }

POST /api/auth/logout
  header: Authorization Bearer
  → { message: 'Déconnexion réussie' }

GET /api/auth/me
  header: Authorization Bearer
  → { user: User }

POST /api/auth/refresh
  header: Authorization Bearer (token proche expiration)
  → { token: string, expiresAt: string }
```

**Contrôle d'accès par rôle :**
```
owner   → accès complet à tout
manager → tout sauf paramètres restaurant, gestion users, suppression définitive
staff   → caisse, réservations, commandes en ligne uniquement
```

**Layout principal (AppLayout.tsx) :**
- Sidebar fixe à gauche (desktop 240px, tablet 64px icônes, mobile : cachée + hamburger)
- Header : nom du restaurant + rôle + avatar + bouton déconnexion
- Zone de contenu avec Suspense + skeleton de chargement
- Indicateur de connexion offline (bandeau orange en haut si hors-ligne)
- Toaster global (react-hot-toast, position top-right)

---

### MODULE 1 — Dashboard

**Routes API :**
```
GET /api/dashboard/summary?date=YYYY-MM-DD
  → {
      caToday: number,
      caPreviousDay: number,
      coversToday: number,
      tablesOccupied: number,
      tablesTotal: number,
      averageTicket: number,
      ordersInProgress: number
    }

GET /api/dashboard/revenue-chart?days=7
  → { labels: string[], revenue: number[], orders: number[] }

GET /api/dashboard/sales-breakdown?date=YYYY-MM-DD
  → { dineIn: number, takeaway: number, delivery: number, online: number }

GET /api/dashboard/top-products?date=YYYY-MM-DD&limit=5
  → { products: { id, name, quantity, revenue }[] }

GET /api/dashboard/alerts
  → {
      stockAlerts: { ingredientId, name, currentStock, minStock }[],
      hrAlerts: { type, employeeId, message }[],
      noShowAlerts: { reservationId, guestName, time }[]
    }
```

**Interface — composants :**
- `<QuickStats />` : grille 2×2 de StatCards (CA / couverts / tables / ticket moyen)
- `<RevenueChart />` : LineChart Recharts 7 jours, deux séries (CA J et J-1)
- `<SalesBreakdown />` : PieChart Recharts répartition types de ventes
- `<TopProducts />` : BarChart horizontal top 5 produits
- `<AlertsWidget />` : liste d'alertes stocks + RH + no-shows avec liens directs
- `<UpcomingReservations />` : liste des 3 prochaines réservations du jour
- Polling automatique toutes les 30 secondes (React Query refetchInterval)

---

### MODULE 2 — Caisse / POS

**Routes API :**
```
GET  /api/products?categoryId=&available=true
GET  /api/categories
GET  /api/tables?status=available
POST /api/orders
  body: { type, tableId?, customerId?, items: [{productId, quantity, notes?}], notes? }
  → { order: Order }

POST /api/orders/:id/items
  body: { productId, quantity, notes? }

PATCH /api/orders/:id/items/:itemId
  body: { quantity?, notes?, status? }

DELETE /api/orders/:id/items/:itemId
  → (annulation d'un article)

POST /api/orders/:id/send-to-kitchen
  → (change tous les items pending → sent_to_kitchen)

POST /api/orders/:id/payment
  body: { paymentMethod, amount?, cashReceived? }
  → { order: Order, change?: number }
  EFFET DE BORD : appelle decrementStockForOrder + JournalService.addEntry(sale)

POST /api/orders/:id/refund
  body: { itemIds?: string[], reason: string }
  → { refundOrder: Order }
  EFFET DE BORD : JournalService.addEntry(refund)

GET  /api/orders?date=&status=&type=&tableId=
GET  /api/orders/:id
GET  /api/pos/z-report?date=YYYY-MM-DD
  → { totalSales, totalRefunds, totalNet, byPaymentMethod, totalTax, openedAt, closedAt, entries[] }

PATCH /api/tables/:id
  body: { status }
```

**Interface POS — layout split-screen :**
```
┌─────────────────────┬───────────────────────────┐
│  Barre recherche    │  TICKET EN COURS          │
│  Filtres catégories │  ─────────────────────    │
│                     │  [Article 1]   x2  12.00  │
│  [Prod] [Prod]      │  [Article 2]   x1   8.50  │
│  [Prod] [Prod]      │  ─────────────────────    │
│  [Prod] [Prod]      │  Sous-total     20.50 €   │
│  [Prod] [Prod]      │  Remise          0.00 €   │
│  [Prod] [Prod]      │  TVA             1.86 €   │
│  [Prod] [Prod]      │  TOTAL TTC      20.50 €   │
│                     │                           │
│                     │  [Envoyer cuisine]        │
│                     │  [Payer]                  │
└─────────────────────┴───────────────────────────┘
   Onglets de tables ouvertes en bas de l'écran
```

**Modal de paiement :**
- Affiche le total TTC
- 4 boutons : Espèces / Carte / Chèque / Ticket-resto
- Si espèces : champ "Montant remis" + calcul de la monnaie automatique
- Bouton "Valider le paiement" → appel API + impression ticket + retour à l'écran vide

**Vue Cuisine `/kitchen` :**
- Grille de tickets (cartes) par table
- Chaque carte affiche : numéro de commande, heure, articles + statuts
- Bouton "Prêt" sur chaque article → change statut `prepared`
- Bouton "Tout prêt" → change tous les articles `prepared`
- Tri par heure (plus anciens en premier)
- Polling toutes les 10 secondes

**CSS d'impression du ticket :**
```css
@media print {
  body * { visibility: hidden; }
  #receipt, #receipt * { visibility: visible; }
  #receipt { position: absolute; left: 0; top: 0; width: 80mm; }
  .no-print { display: none !important; }
}
```

---

### MODULE 3 — Réservations

**Routes API :**
```
GET  /api/reservations?date=&week=&status=&tableId=
  → { reservations: Reservation[] }

POST /api/reservations
  body: { date, time, partySize, duration?, tableId?,
          customerId? | { firstName, lastName, email?, phone? },
          specialRequests?, notes?, source }
  → { reservation: Reservation }
  EFFET DE BORD : envoi email de confirmation si SMTP configuré

PATCH /api/reservations/:id
  body: (champs partiels)

PATCH /api/reservations/:id/status
  body: { status: 'confirmed'|'seated'|'completed'|'cancelled'|'no_show' }
  EFFET DE BORD si seated : PATCH /api/tables/:tableId { status: 'occupied' }

DELETE /api/reservations/:id

GET /api/reservations/availability?date=YYYY-MM-DD&time=HH:MM&partySize=N&duration=90
  → { available: boolean, suggestedTables: Table[], conflictReason?: string }

POST /api/reservations/public (route SANS auth — pour le widget)
  body: { restaurantId, date, time, partySize, firstName, lastName, email, phone, specialRequests? }
  → { reservation: { id, confirmationCode }, message }

GET /api/tables?section=
```

**Interface :**
- Vue calendrier semaine : timeline verticale par créneau de 15 min, colonnes par table
- Vue liste : tableau filtrable avec statuts colorés
- Formulaire slide-over (Sheet shadcn) pour créer/modifier une réservation
- Plan de salle interactif : grille de tables avec statuts visuels
- Autocomplétion client : recherche sur nom/email/téléphone en tapant

---

### MODULE 4 — Commandes en ligne

**Routes API :**
```
GET  /api/online-orders?status=&date=
POST /api/online-orders/accept/:id
POST /api/online-orders/reject/:id    body: { reason }
POST /api/online-orders/ready/:id
POST /api/online-orders/delivered/:id
GET  /api/online-orders/stats?period=week|month
  → { direct: { count, revenue }, aggregators: { name, count, revenue, commission }[] }

# Routes PUBLIQUES (sans auth)
GET  /api/public/menu/:restaurantId
  → { restaurant: { name, logo }, categories: CategoryWithProducts[] }

POST /api/public/order
  body: { restaurantId, items: [{productId, quantity}], type: 'online'|'delivery',
          customer: { name, email, phone }, deliveryAddress?, notes? }
  → { orderId, trackingToken, estimatedTime }

GET /api/public/order/:trackingToken
  → { status, estimatedTime, items }
```

---

### MODULE 5 — Stocks

**Routes API :**
```
GET    /api/ingredients?category=&supplierId=&stockStatus=ok|low|critical
POST   /api/ingredients
PATCH  /api/ingredients/:id
DELETE /api/ingredients/:id     (soft delete)

GET    /api/stock-movements?ingredientId=&type=&from=&to=&limit=&offset=
POST   /api/stock-movements
  body: { ingredientId, type, quantity, unitCost?, reference?, notes? }
  EFFET DE BORD : UPDATE ingredients.currentStock

GET    /api/suppliers
POST   /api/suppliers
PATCH  /api/suppliers/:id

GET    /api/recipes
GET    /api/recipes/:productId
POST   /api/recipes           body: { productId, ingredients: [{ingredientId, quantity}] }
PATCH  /api/recipes/:id

GET    /api/stock/alerts
  → { critical: Ingredient[], low: Ingredient[] }

GET    /api/stock/forecast?targetDate=YYYY-MM-DD
  → { suggestions: { ingredientId, name, currentStock, forecastConsumption,
                     suggestedOrder, supplierId, unitCost }[] }

GET    /api/stock/food-cost?productId=
  → { productId, productName, priceTtc, recipeCost, margin, marginPercent }
```

**Algorithme de prévision (forecastService.ts) :**
```
Pour chaque ingrédient :
1. Récupère les mouvements de type 'consumption' des 4 semaines précédentes au même jour de semaine
2. Calcule la moyenne de consommation journalière
3. suggestedOrder = max(0, forecastConsumption - currentStock + idealStock)
4. Groupe les suggestions par fournisseur pour générer les bons de commande suggérés
```

---

### MODULE 6 — RH & Planning

**Routes API :**
```
GET    /api/employees?isActive=true
POST   /api/employees
  body: { firstName, lastName, role, contractType, hoursPerWeek, hourlyRate,
          startDate, phone?, email?, socialSecurityNumber?, iban? }
  NOTE : chiffrer socialSecurityNumber et iban avec encryptionService
PATCH  /api/employees/:id
DELETE /api/employees/:id     (soft delete)

GET    /api/shifts?week=YYYY-Www&employeeId=
  → { shifts: Shift[], weekSummary: { employeeId, plannedHours, overtime }[] }
POST   /api/shifts
  body: { employeeId, date, startTime, endTime, breakDuration?, notes? }
  VALIDATION : vérifie repos 11h minimum entre shifts + alerte si > 35h/semaine
PATCH  /api/shifts/:id
DELETE /api/shifts/:id

POST   /api/time-records/clock-in
  body: { employeeId }      (auth JWT ou PIN employé)
  → { timeRecord: TimeRecord }
POST   /api/time-records/clock-out
  body: { employeeId }
  → { timeRecord: TimeRecord, totalHours: number }
GET    /api/time-records?employeeId=&month=YYYY-MM

GET    /api/hr/alerts
  → {
      insufficientRest: { employeeId, date, hoursRest }[],   # < 11h entre 2 shifts
      longShifts: { employeeId, date, duration }[],          # > 10h
      weeklyOvertime: { employeeId, week, overtimeHours }[]
    }

GET    /api/hr/monthly-report?month=YYYY-MM&employeeId=
  → { plannedHours, actualHours, overtimeHours, absences, laborCost }

GET    /api/hr/monthly-export?month=YYYY-MM
  format: CSV
  colonnes: employé, date, entrée, sortie, pause, heures travaillées, heures sup
```

**Règles HCR à appliquer automatiquement :**
```
Repos entre deux shifts          : minimum 11 heures
Durée maximale d'un shift        : 10 heures (alerte si dépassé)
Repos hebdomadaire               : minimum 35 heures consécutives / semaine
Seuil heures supplémentaires     : > 35h/semaine (taux 125% jusqu'à 43h, 150% au-delà)
```

---

### MODULE 7 — CRM

**Routes API :**
```
GET    /api/customers?search=&segment=vip|inactive|birthday&limit=&offset=
POST   /api/customers
PATCH  /api/customers/:id
GET    /api/customers/:id
GET    /api/customers/:id/history
  → { orders: Order[], reservations: Reservation[], loyaltyPoints }
DELETE /api/customers/:id
  RGPD : ne supprime pas, met isDeleted=true, anonymise prénom/nom/email/téléphone
POST   /api/customers/:id/loyalty
  body: { action: 'add'|'redeem', points: number }
GET    /api/customers/segments
  → { vip: number, inactive: number, birthdays: Customer[], total: number }
```

**Calcul automatique au moment du paiement d'une commande :**
```
Si customerId est renseigné :
  customers.totalVisits += 1
  customers.totalSpent += order.totalTtc
  customers.lastVisitAt = now
  customers.loyaltyPoints += floor(order.totalTtc)  // 1 point par euro
  customers.isVip = totalVisits >= 10 || totalSpent >= 500
```

---

### MODULE 8 — Rapports

**Routes API :**
```
GET /api/reports/daily?date=YYYY-MM-DD
  → { revenue, orders, covers, averageTicket, byPaymentMethod, topProducts, laborCost }

GET /api/reports/monthly?month=YYYY-MM
  → { weeklyRevenue: { week, revenue }[], comparison: { current, previous, change },
      foodCost, laborCost, grossMargin, topProducts }

GET /api/reports/hr?month=YYYY-MM
  → { employees: { id, name, plannedHours, actualHours, laborCost, absences }[] }

GET /api/reports/food-cost?month=YYYY-MM
  → { products: { name, revenue, cost, margin, marginPercent }[], totalMargin }

GET /api/reports/export?type=daily|monthly|hr|food-cost&period=&format=csv
  Content-Type: text/csv
  Content-Disposition: attachment; filename="rapport-[type]-[period].csv"
```

**Cron job nightly (jobs/nightlyAggregation.ts) :**
```typescript
// Se déclenche à 23:50 chaque soir
// Calcule et insère/met à jour la ligne daily_stats pour la journée
import cron from 'node-cron';
cron.schedule('50 23 * * *', async () => {
  await reportService.aggregateDailyStats(new Date());
});
```

---

### MODULE 9 — Paramètres

**Sections et routes :**
```
GET  /api/restaurant            → infos restaurant
PATCH /api/restaurant           body: { name?, address?, phone?, email?, logoUrl?, openingHours? }

GET  /api/users                 → liste utilisateurs du restaurant
POST /api/users/invite          body: { email, role }  → envoie email invitation
PATCH /api/users/:id/role       body: { role }
DELETE /api/users/:id           (désactive le compte)

GET  /api/restaurant/config     → config caisse, TVA par défaut, modes de paiement
PATCH /api/restaurant/config    body: config partielle

GET  /api/restaurant/backup     → téléchargement du fichier SQLite (owner uniquement)
POST /api/restaurant/restore    → upload et restauration (owner uniquement, DANGER)

DELETE /api/restaurant/data     → suppression totale du compte (RGPD, confirmer x2)
```

---

## SECTION 7 — INTERFACE UTILISATEUR

### Design System

**Palette de couleurs (tailwind.config.ts étendu plus haut) :**
```
primary   → vert forêt #1a6b4a  (actions principales, navigation active)
secondary → orange    #f97316   (CTAs secondaires, badges promotionnels)
danger    → rouge     #dc2626   (erreurs, suppression, alertes critiques)
warning   → ambre     #d97706   (avertissements, stocks bas)
success   → vert clair #16a34a  (confirmations, stocks OK)
neutral   → slate     (textes, bordures, fonds)
```

**Composants globaux à créer (`components/ui/`) :**

```tsx
// PageHeader — en-tête de chaque page
interface PageHeaderProps {
  title: string;
  subtitle?: string;
  actions?: React.ReactNode;  // boutons en haut à droite
  breadcrumb?: { label: string; href?: string }[];
}

// StatCard — carte métrique
interface StatCardProps {
  title: string;
  value: string | number;
  unit?: string;            // ex: "€", "couverts"
  change?: number;          // % de changement (positif = vert, négatif = rouge)
  changeLabel?: string;     // ex: "vs hier"
  icon: React.ComponentType<{ size: number }>;
  trend?: 'up' | 'down' | 'neutral';
}

// DataTable — tableau de données paginé
interface DataTableProps<T> {
  columns: ColumnDef<T>[];
  data: T[];
  isLoading: boolean;
  onRowClick?: (row: T) => void;
  pagination?: { total: number; page: number; pageSize: number; onPageChange: (p: number) => void };
  emptyMessage?: string;
}

// EmptyState — état vide illustré
interface EmptyStateProps {
  icon: React.ComponentType<{ size: number; className?: string }>;
  title: string;
  description: string;
  action?: { label: string; onClick: () => void };
}

// StatusBadge — badge statut coloré
type OrderStatus = 'pending' | 'in_progress' | 'ready' | 'served' | 'paid' | 'cancelled';
type ReservationStatus = 'pending' | 'confirmed' | 'seated' | 'completed' | 'cancelled' | 'no_show';
// Couleurs des statuts (définir dans constants.ts)
const STATUS_CONFIG = {
  pending:     { label: 'En attente',    color: 'bg-yellow-100 text-yellow-800' },
  in_progress: { label: 'En cours',      color: 'bg-blue-100 text-blue-800'    },
  ready:       { label: 'Prêt',          color: 'bg-green-100 text-green-800'  },
  served:      { label: 'Servi',         color: 'bg-purple-100 text-purple-800'},
  paid:        { label: 'Payé',          color: 'bg-gray-100 text-gray-800'    },
  cancelled:   { label: 'Annulé',        color: 'bg-red-100 text-red-800'      },
  confirmed:   { label: 'Confirmée',     color: 'bg-green-100 text-green-800'  },
  seated:      { label: 'Installée',     color: 'bg-blue-100 text-blue-800'    },
  completed:   { label: 'Terminée',      color: 'bg-gray-100 text-gray-800'    },
  no_show:     { label: 'Non venu',      color: 'bg-orange-100 text-orange-800'},
};
```

**Breakpoints responsive :**
```
sm: 640px   — mobile landscape
md: 768px   — tablet portrait (sidebar icônes)
lg: 1024px  — tablet landscape / laptop (sidebar complète)
xl: 1280px  — desktop

Pages spéciales :
  /kitchen → optimisée lg (1024px) — tablette en cuisine
  /clock   → optimisée sm (375px) — smartphone du personnel
  /widget  → optimisée sm (375px) — iframe de réservation
  /order   → optimisée sm (375px) — menu en ligne mobile
```

**Formatage obligatoire (lib/utils.ts) :**
```typescript
import { format, parseISO } from 'date-fns';
import { fr } from 'date-fns/locale';

export const formatCurrency = (amount: number): string =>
  new Intl.NumberFormat('fr-FR', { style: 'currency', currency: 'EUR' }).format(amount);

export const formatDate = (date: string | Date, pattern = 'dd MMMM yyyy'): string =>
  format(typeof date === 'string' ? parseISO(date) : date, pattern, { locale: fr });

export const formatTime = (time: string): string => time.slice(0, 5); // HH:MM

export const formatPercent = (value: number, decimals = 1): string =>
  `${value >= 0 ? '+' : ''}${value.toFixed(decimals)}%`;

export const cn = (...classes: (string | undefined | null | false)[]): string =>
  classes.filter(Boolean).join(' ');
```

---

## SECTION 8 — DONNÉES DE DÉMONSTRATION (SEED COMPLET)

> Fichier : `packages/server/src/db/seed.ts`
> Ce fichier doit être idempotent : si lancé deux fois, il ne duplique pas les données.
> Utilise `INSERT OR IGNORE` ou vérifie l'existence avant d'insérer.

```
RESTAURANT
  Nom         : Le Petit Bistrot
  Adresse     : 47 rue de la Roquette
  Ville       : Paris
  Code postal : 75011
  SIRET       : 12345678900012
  Téléphone   : 01 43 57 89 12
  Email       : contact@lepetitbistrot.fr
  TVA défaut  : 10%

UTILISATEURS (mot de passe : Demo1234! pour tous)
  1. Marie Dupont    | owner   | admin@restauhub.fr
  2. Thomas Martin   | manager | manager@restauhub.fr
  3. Sophie Bernard  | staff   | staff@restauhub.fr

CATÉGORIES (8)
  1. Entrées        | couleur #ef4444 | icône: leaf
  2. Plats du jour  | couleur #f97316 | icône: star
  3. Viandes        | couleur #dc2626 | icône: beef
  4. Poissons       | couleur #0ea5e9 | icône: fish
  5. Végétarien     | couleur #22c55e | icône: salad
  6. Desserts       | couleur #a855f7 | icône: cake
  7. Boissons       | couleur #06b6d4 | icône: wine
  8. Menus          | couleur #1a6b4a | icône: book

PRODUITS (28 — prix TTC)
  Entrées :
    Soupe à l'oignon gratinée       — 9.50€  TVA 10%
    Terrine de campagne maison      — 10.50€ TVA 10%
    Salade de chèvre chaud          — 11.00€ TVA 10%
    Carpaccio de bœuf               — 13.50€ TVA 10%
  Plats du jour (rotatifs) :
    Plat du jour                    — 14.50€ TVA 10%
    Suggestion du chef              — 17.00€ TVA 10%
  Viandes :
    Steak frites (pièce du boucher) — 22.00€ TVA 10%
    Entrecôte sauce bordelaise      — 26.00€ TVA 10%
    Magret de canard aux cerises    — 24.00€ TVA 10%
    Confit de canard                — 21.00€ TVA 10%
  Poissons :
    Dos de cabillaud beurre blanc   — 23.00€ TVA 10%
    Saumon mi-cuit                  — 21.00€ TVA 10%
    Moules marinières               — 16.50€ TVA 10%
  Végétarien :
    Risotto champignons truffes     — 18.00€ TVA 10%
    Aubergines à la parmesane       — 16.00€ TVA 10%
    Quiche maison + salade          — 13.50€ TVA 10%
  Desserts :
    Crème brûlée                    — 7.50€  TVA 10%
    Moelleux au chocolat            — 8.00€  TVA 10%
    Tarte tatin                     — 7.50€  TVA 10%
    Fromages affinés                — 9.00€  TVA 10%
  Boissons :
    Eau minérale 50cl               — 3.50€  TVA 5.5%
    Carafe d'eau (gratuite)         — 0.00€  TVA 0%
    Café expresso                   — 2.50€  TVA 5.5%
    Café allongé                    — 2.80€  TVA 5.5%
    Vin rouge verre (maison)        — 4.50€  TVA 5.5%
    Vin blanc verre (maison)        — 4.50€  TVA 5.5%
    Pichet vin 50cl                 — 9.00€  TVA 5.5%
    Bière pression 25cl             — 4.00€  TVA 5.5%

TABLES (12)
  Salle :
    T1: 2 couverts | T2: 2 couverts | T3: 4 couverts | T4: 4 couverts
    T5: 4 couverts | T6: 6 couverts | T7: 6 couverts | T8: 8 couverts
  Terrasse :
    T9: 4 couverts | T10: 4 couverts | T11: 6 couverts | T12: 2 couverts

FOURNISSEURS (4)
  1. Métro France         | métropole@metro.fr      | Tel: 01 41 86 53 00
  2. Rungis Direct        | commandes@rungis-d.fr   | Tel: 01 46 87 00 00
  3. Cave du Bistrot      | commandes@cavedubistrot.fr
  4. Pain & Co Artisan    | boulangerie@painco.fr

INGRÉDIENTS (35 — avec stocks variés pour tester les alertes)
  Critiques (currentStock < minStock) :
    Bœuf (kg)       — stock 0.5, min 2, idéal 5   | Rungis Direct
    Saumon (kg)      — stock 0.3, min 1, idéal 3   | Rungis Direct
    Crème fraîche (l)— stock 0.2, min 1, idéal 3   | Métro France

  Bas (currentStock entre min et idéal/2) :
    Farine (kg)      — stock 3, min 2, idéal 10    | Métro France
    Beurre (kg)      — stock 0.8, min 0.5, idéal 3 | Métro France
    Œufs (pièce)     — stock 12, min 6, idéal 30   | Métro France

  OK :
    Vin rouge (l)    — stock 15, min 5, idéal 20   | Cave du Bistrot
    Vin blanc (l)    — stock 12, min 5, idéal 20   | Cave du Bistrot
    Pommes de terre (kg) — stock 10, min 3, idéal 15 | Rungis Direct
    Champignons (kg) — stock 2.5, min 1, idéal 5  | Rungis Direct
    Tomates (kg)     — stock 5, min 2, idéal 8     | Rungis Direct
    Huile olive (l)  — stock 3, min 1, idéal 5     | Métro France
    Sel (kg)         — stock 2, min 0.5, idéal 3   | Métro France
    Poivre (kg)      — stock 0.3, min 0.1, idéal 0.5 | Métro France
    Pain (pièce)     — stock 20, min 10, idéal 30  | Pain & Co Artisan
    ... (compléter à 35 ingrédients)

RECETTES (5 minimum — pour tester le food costing et le déstockage)
  Steak frites :
    Bœuf      0.250 kg
    Pommes de terre 0.350 kg
    Beurre    0.020 kg
    Huile     0.030 l
  Soupe à l'oignon :
    Oignons   0.200 kg
    Beurre    0.030 kg
    Gruyère   0.050 kg
  Crème brûlée :
    Œufs      2 pièces
    Crème fraîche 0.150 l
    Sucre     0.040 kg
  Salade chèvre chaud :
    Salade    0.100 kg
    Chèvre    0.080 kg
    Pain      1 pièce
  Moelleux chocolat :
    Chocolat  0.080 kg
    Beurre    0.060 kg
    Œufs      2 pièces
    Farine    0.040 kg

EMPLOYÉS (5)
  1. Jean-Pierre Moreau | Chef de cuisine | CDI | 35h | 16€/h | 01/03/2022
  2. Camille Rousseau   | Chef de partie  | CDI | 35h | 13€/h | 15/06/2023
  3. Lucas Petit        | Serveur         | CDI | 35h | 12€/h | 01/09/2022
  4. Emma Blanc         | Serveuse        | CDD | 25h | 12€/h | 01/06/2024
  5. Hugo Martin        | Plongeur        | Extra | 20h | 11.65€/h | —

PLANNING (shifts cette semaine)
  Lun-Ven : service midi (11:00-16:00) + service soir (18:00-23:30)
  Sam     : service midi (11:00-16:00) + service soir (18:00-00:30)
  Dim     : service midi uniquement (11:00-15:00)
  Créer des shifts réalistes pour les 5 employés sur 2 semaines

CLIENTS (15)
  Mix de : clients VIP (>10 visites), clients réguliers (5-10 visites),
           clients occasionnels (1-4 visites), clients inactifs (dernière visite >60j)
           + 1 client avec anniversaire ce mois-ci
  Champs renseignés : prénom, nom, email, téléphone, historique de visites, points fidélité

COMMANDES HISTORIQUES (180 commandes sur 30 jours)
  Distribution réaliste :
    Lun-Jeu : 15-20 commandes/jour (8 midi, 10 soir)
    Ven-Sam : 25-35 commandes/jour (12 midi, 20 soir)
    Dim     : 10-15 commandes/jour (midi uniquement)
  Types : 70% dine_in, 20% takeaway, 10% delivery
  Statuts : tous 'paid' (pour les graphiques dashboard)
  Montants : entre 15€ et 120€ selon la table
  Items : 2 à 6 articles par commande
  Entrée dans cash_journal pour chaque commande (hash chaîné)
  Mise à jour daily_stats pour chaque jour

RÉSERVATIONS
  Aujourd'hui : 6 réservations (confirmées, entre 12h et 21h30)
  Cette semaine : 12 réservations supplémentaires
  1 réservation annulée (pour tester le filtre)
  1 réservation no_show (pour tester les alertes)
```

---

## SECTION 9 — TESTS

### Configuration (vitest.config.ts à la racine)
```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    include: ['packages/*/src/**/*.test.ts'],
    setupFiles: ['./test/setup.ts'],
  },
});
```

### Tests prioritaires à écrire

**1. JournalService (NF525)**
```typescript
// packages/server/src/services/__tests__/journalService.test.ts
describe('JournalService', () => {
  test('computeContentHash est déterministe', ...)
  test('addEntry incrémente sequenceNumber', ...)
  test('chainHash dépend du hash précédent', ...)
  test('verifyChain retourne valid:true sur chaîne intègre', ...)
  test('verifyChain détecte une modification dans la chaîne', ...)
})
```

**2. StockService (déstockage)**
```typescript
describe('StockService', () => {
  test('decrementStockForOrder décrémente les bons ingrédients', ...)
  test('loggue un warning si recette manquante (sans planter)', ...)
  test('crée un stock_movement de type consumption', ...)
})
```

**3. HrService (calculs HCR)**
```typescript
describe('HrService', () => {
  test('détecte un repos < 11h entre deux shifts', ...)
  test('calcule les heures supplémentaires > 35h/semaine', ...)
  test('détecte un shift > 10h sans pause', ...)
})
```

**4. Schémas Zod (validation)**
```typescript
describe('Schémas Zod', () => {
  test('createOrderSchema rejette une quantité négative', ...)
  test('createReservationSchema rejette une date passée', ...)
  test('loginSchema rejette un email malformé', ...)
})
```

**5. Tests API (intégration)**
```typescript
describe('POST /api/auth/login', () => {
  test('retourne un token JWT pour les bons identifiants', ...)
  test('retourne 401 pour un mauvais mot de passe', ...)
  test('rate limite après 5 tentatives échouées', ...)
})

describe('POST /api/orders/:id/payment', () => {
  test('crée une entrée dans cash_journal', ...)
  test('décrémente les stocks', ...)
  test('met à jour le statut de la commande à paid', ...)
  test('met à jour les statistiques du client', ...)
})
```

---

## SECTION 10 — CHECKLIST DE VALIDATION PAR MODULE

> À vérifier obligatoirement avant de passer au module suivant.

```
MODULE 0 — Auth & Layout
  [ ] npm run dev démarre sans erreur
  [ ] npx tsc --noEmit → 0 erreur dans tous les packages
  [ ] Login avec admin@restauhub.fr / Demo1234! fonctionne
  [ ] JWT est stocké en localStorage via Zustand persist
  [ ] Sidebar affiche les 9 entrées dans le bon ordre
  [ ] Indicateur offline visible si réseau coupé
  [ ] Route /login redirige vers /dashboard si déjà connecté

MODULE 1 — Dashboard
  [ ] Métriques du jour affichées (data seed visible)
  [ ] Les 3 graphiques Recharts s'affichent sans erreur
  [ ] Alertes stocks critiques listées (bœuf, saumon, crème)
  [ ] Polling toutes les 30s vérifié (Network tab devtools)

MODULE 2 — POS
  [ ] Produits chargés depuis le seed et filtrables par catégorie
  [ ] Ajout de produits au panier avec calcul TTC correct
  [ ] Paiement complet → entrée dans cash_journal vérifiable
  [ ] Stocks decrementés après paiement (vérifier via /api/ingredients)
  [ ] Impression ticket : window.print() sur la bonne zone
  [ ] Mode offline : commande créée sans réseau puis synchronisée
  [ ] Vue /kitchen affiche les tickets envoyés en cuisine

MODULE 3 — Réservations
  [ ] Calendrier semaine s'affiche avec les réservations du seed
  [ ] Création de réservation avec client existant (autocomplétion)
  [ ] Passage de statut pending → confirmed → seated fonctionne
  [ ] Table marquée 'occupied' quand la réservation passe à 'seated'
  [ ] Route publique /widget/[restaurantId] accessible sans auth

MODULE 4 — Commandes en ligne
  [ ] Route publique /order/[restaurantId] affiche le menu
  [ ] Commande créée depuis le menu public visible dans l'interface staff
  [ ] Statistiques canal direct vs agrégateurs affichées

MODULE 5 — Stocks
  [ ] Liste des ingrédients avec indicateurs couleur correct
  [ ] Alerte visible pour bœuf, saumon, crème fraîche
  [ ] Réception fournisseur → stock incrémenté + mouvement créé
  [ ] Prévisions affichent des suggestions de commande

MODULE 6 — RH
  [ ] Planning semaine affiche les shifts du seed
  [ ] Alertes HCR affichées si repos < 11h (créer un conflit de test)
  [ ] Badgeage /clock fonctionne sur mobile (375px)
  [ ] Export CSV mensuel téléchargeable

MODULE 7 — CRM
  [ ] Clients listés avec segmentation (VIP, inactifs, anniversaires)
  [ ] Fiche client affiche historique commandes + réservations
  [ ] Suppression RGPD anonymise les données (vérifier en BDD)

MODULE 8 — Rapports
  [ ] Rapport quotidien cohérent avec les données du dashboard
  [ ] Export CSV fonctionne et s'ouvre correctement dans Excel

MODULE 9 — Paramètres
  [ ] Informations restaurant modifiables et sauvegardées
  [ ] Téléchargement de la base SQLite fonctionne

FINAL
  [ ] npm run build termine sans erreur
  [ ] PWA installable (manifest correct, Service Worker actif)
  [ ] Toutes les routes protégées renvoient 401 sans JWT
  [ ] Aucune erreur dans la console navigateur
  [ ] Le fichier README.md est complet et fonctionnel
```

---

## SECTION 11 — README.md À GÉNÉRER

Le fichier README.md à la racine doit contenir :

```markdown
# RestauHub — Application de gestion pour la restauration

## Vue d'ensemble
[description du projet, liste des modules, captures d'écran placeholder]

## Prérequis
- Node.js >= 20.0.0
- npm >= 10.0.0

## Installation
git clone [url]
cd restauhub
cp .env.example .env
npm install
npm run db:migrate
npm run db:seed
npm run dev

## Comptes de démonstration
| Rôle    | Email                   | Mot de passe |
|---------|-------------------------|--------------|
| Owner   | admin@restauhub.fr      | Demo1234!    |
| Manager | manager@restauhub.fr    | Demo1234!    |
| Staff   | staff@restauhub.fr      | Demo1234!    |

## URLs
- Application : http://localhost:5173
- API         : http://localhost:3001
- Widget réservation : http://localhost:5173/widget/[restaurantId]
- Menu en ligne      : http://localhost:5173/order/[restaurantId]
- Vue cuisine        : http://localhost:5173/kitchen
- Badgeage           : http://localhost:5173/clock

## Variables d'environnement
[tableau de toutes les variables .env avec description]

## Architecture
[description monorepo, stack, schéma BDD simplifié]

## Commandes utiles
npm run db:reset     # recrée la BDD et reseed
npm run db:studio    # interface Drizzle Studio
npm run typecheck    # vérifie TypeScript sans compiler
npm run lint         # ESLint sur tous les packages
npm run test         # lance tous les tests

## Licence
MIT
```

---

**═══════════════════════════════════════════**
**FIN DU PROMPT MAÎTRE v2 — RESTAUHUB**
**═══════════════════════════════════════════**

Tu as maintenant toutes les informations nécessaires pour construire RestauHub de A à Z.
Commence par la SECTION 4 (fichiers de configuration), puis suis l'ordre des modules de la SECTION 6.
Valide la checklist de la SECTION 10 après chaque module.
Ne demande pas de confirmation — commence immédiatement par créer la structure de dossiers.
