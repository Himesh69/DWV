# Graph Report - DWV  (2026-12-15)

## Corpus Check
- 162 files · ~60,125 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 21 file(s) not represented in the graph (top: (none) 13, .toml 4, .example 2)

## Summary
- 443 nodes · 784 edges · 39 communities (18 shown, 21 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 24 edges (avg confidence: 0.95)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 18
- Community 19
- Community 20
- Community 21
- Community 22
- Community 23
- Community 24
- Community 26
- Community 27
- Community 28

## God Nodes (most connected - your core abstractions)
1. `react` - 28 edges
2. `Warranty` - 22 edges
3. `lucide-react` - 20 edges
4. `ReceiptOCRService` - 17 edges
5. `Button()` - 16 edges
6. `react-router-dom` - 15 edges
7. `App()` - 15 edges
8. `Card()` - 15 edges
9. `WarrantyViewSet` - 14 edges
10. `Notification` - 12 edges

## Surprising Connections (you probably didn't know these)
- `Notification` --uses--> `Warranty`  [INFERRED]
  backend/notifications/models.py → backend/warranties/models.py
- `check_warranties_and_notify()` --uses--> `Notification`  [INFERRED]
  backend/notifications/services.py → backend/notifications/models.py
- `create_notification()` --uses--> `Notification`  [INFERRED]
  backend/notifications/services.py → backend/notifications/models.py
- `NotificationViewSet` --uses--> `Notification`  [INFERRED]
  backend/notifications/views.py → backend/notifications/models.py
- `NotificationViewSet` --uses--> `NotificationSerializer`  [INFERRED]
  backend/notifications/views.py → backend/notifications/serializers.py

## Import Cycles
- None detected.

## Communities (39 total, 21 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.14
Nodes (32): App(), ProtectedRoute(), Badge(), Button(), Card(), DashboardLayout(), FileUploadZone(), Input() (+24 more)

### Community 3 - "Community 3"
Cohesion: 0.10
Nodes (9): LoginSerializer, RegisterSerializer, Meta, UserSerializer, Meta, LoginView, ProfileView, RegisterView (+1 more)

### Community 4 - "Community 4"
Cohesion: 0.08
Nodes (6): UserAdmin, User, Meta, UserManager, api_root(), health_check()

### Community 5 - "Community 5"
Cohesion: 0.09
Nodes (22): fromDatabase, fromService, generateValue, key, sync, value, name, property (+14 more)

### Community 6 - "Community 6"
Cohesion: 0.15
Nodes (5): Command, check_warranties_and_notify(), create_notification(), get_notification_message(), send_email_notification()

### Community 7 - "Community 7"
Cohesion: 0.12
Nodes (7): Migration, Migration, Migration, Migration, Migration, Migration, Migration

### Community 8 - "Community 8"
Cohesion: 0.18
Nodes (8): axios@^1.13.2, NotificationBell(), NotificationDropdown(), NotificationItem(), api, authService, notificationService, axios

### Community 9 - "Community 9"
Cohesion: 0.15
Nodes (6): PublicWarrantySerializer, Meta, WarrantyCreateSerializer, Meta, WarrantyListSerializer, Meta

### Community 11 - "Community 11"
Cohesion: 0.15
Nodes (3): WarrantyAdmin, Warranty, Meta

### Community 12 - "Community 12"
Cohesion: 0.21
Nodes (4): Notification, Meta, NotificationSerializer, Meta

### Community 13 - "Community 13"
Cohesion: 0.18
Nodes (3): WarrantySerializer, Meta, WarrantyViewSet

### Community 14 - "Community 14"
Cohesion: 0.15
Nodes (13): devDependencies, autoprefixer@^10.4.23, @eslint/js@^9.39.1, eslint-plugin-react-refresh@^0.4.24, globals@^16.5.0, postcss@^8.5.6, @types/react@^19.2.5, autoprefixer (+5 more)

### Community 15 - "Community 15"
Cohesion: 0.17
Nodes (12): dependencies, clsx@^2.1.1, lucide-react@^0.562.0, qrcode@^1.5.4, react@^19.2.0, react-dom@^19.2.0, react-router-dom@^7.12.0, tailwind-merge@^3.4.0 (+4 more)

### Community 16 - "Community 16"
Cohesion: 0.20
Nodes (3): NotificationsConfig, UsersConfig, WarrantiesConfig

### Community 18 - "Community 18"
Cohesion: 0.22
Nodes (8): eslint-plugin-react-hooks@^7.0.1, @types/react-dom@^19.2.3, name, private, type, version, eslint-plugin-react-hooks, @types/react-dom

### Community 21 - "Community 21"
Cohesion: 0.33
Nodes (5): currentUser, stats, warranties, date-fns@^4.1.0, date-fns

### Community 22 - "Community 22"
Cohesion: 0.40
Nodes (4): vite@^7.2.4, @vitejs/plugin-react@^5.1.1, vite, @vitejs/plugin-react

### Community 23 - "Community 23"
Cohesion: 0.40
Nodes (5): scripts, build, dev, lint, preview

## Knowledge Gaps
- **21 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ReceiptOCRService` connect `Community 2` to `Community 1`, `Community 13`, `Community 9`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **Are the 9 inferred relationships involving `Warranty` (e.g. with `Notification` and `check_warranties_and_notify()`) actually correct?**
  _`Warranty` has 9 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.14095583787053842 - nodes in this community are weakly interconnected._
- **Why does `Warranty` connect `Community 11` to `Community 6`, `Community 9`, `Community 12`, `Community 13`, `Community 19`, `Community 20`?**
  _High betweenness centrality (0.071) - this node is a cross-community bridge._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.058029689608636977 - nodes in this community are weakly interconnected._
- **Why does `WarrantyViewSet` connect `Community 13` to `Community 9`, `Community 2`, `Community 11`, `Community 20`?**
  _High betweenness centrality (0.040) - this node is a cross-community bridge._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.07954545454545454 - nodes in this community are weakly interconnected._