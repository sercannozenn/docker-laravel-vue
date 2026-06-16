# Multi-PHP Docker Geliştirme Ortamı

Tek `docker compose up` ile PHP 7.1 → 8.4 arası birden çok sürümü, MySQL/PostgreSQL/Redis, arama motorları (Elasticsearch / Meilisearch) ve yönetim araçlarını (phpMyAdmin / pgAdmin) ayağa kaldıran, çok-projeli yerel geliştirme ortamı.

Projelerini `projects/` altına koyar, nginx'e bir server bloğu eklersin; tek nginx + sürüm-bazlı PHP-FPM container'ları üzerinden servis edilirler. Laravel/Symfony veya düz PHP — fark etmez.

## Hızlı başlangıç

```bash
git clone <repo-url> docker-dev-env
cd docker-dev-env
cp .env.example .env          # değerleri düzenle

docker compose up -d          # varsayılan servisler (aşağıdaki tabloya bak)
```

Ardından `http://localhost:8000` (örnek app) veya `/etc/hosts`'a `127.0.0.1 app.test` ekleyip `http://app.test`.

## Profiller — sadece ihtiyacın olanı çalıştır

Varsayılan `up` yalnızca temel servisleri (PHP 8.1–8.4, MySQL 5.7, Redis, phpMyAdmin, nginx) başlatır. Geri kalanlar profile'lara ayrılmıştır:

```bash
docker compose --profile postgres up -d     # PostgreSQL + pgAdmin
docker compose --profile search up -d        # Elasticsearch + Meilisearch
docker compose --profile extra-db up -d       # MySQL 8.1 + 9.7
docker compose --profile tools up -d          # p3x Redis UI
docker compose --profile legacy up -d         # PHP 7.1 / 7.2 / 7.3 / 7.4 / 8.0

# Birden fazla profili birlikte:
docker compose --profile postgres --profile search up -d
```

## Yeni proje ekleme

1. Projeyi `projects/<proje>` altına koy.
2. `docker/nginx/default.conf` içine bir `server {}` bloğu ekle (dosyadaki örnekleri kopyala): `root` → `projects/<proje>/public/`, `fastcgi_pass` → projenin PHP sürümü.
3. Domain kullanacaksan host `/etc/hosts`'a ekle: `127.0.0.1 <proje>.test`.
4. `docker compose restart nginx`.

## Port haritası

| Servis | Port | Profil |
|---|---|---|
| nginx | 80, 8000, 8888 | (varsayılan) |
| MySQL 5.7 | 3306 | (varsayılan) |
| Redis | 6379 | (varsayılan) |
| phpMyAdmin | 8080 | (varsayılan) |
| MySQL 8.1 / 9.7 | 3307 / 3308 | extra-db |
| PostgreSQL | 5432 | postgres |
| pgAdmin | 5050 | postgres |
| Elasticsearch | 9200, 9300 | search |
| Meilisearch | 7700 | search |
| p3x Redis UI | 7843 | tools |

### PHP-FPM portları / Xdebug

| Sürüm | FPM | Xdebug | Profil |
|---|---|---|---|
| 8.4 | 10008 | 6004 | (varsayılan) |
| 8.3 | 10007 | 6003 | (varsayılan) |
| 8.2 | 10006 | 6002 | (varsayılan) |
| 8.1 | 10002 | 6001 | (varsayılan) |
| 8.0 | 10000 | — | legacy |
| 7.4 | 10001 | — | legacy |
| 7.3 | 10005 | — | legacy |
| 7.2 | 10010 | 6000 | legacy |
| 7.1 | 10003 | — | legacy |

## Notlar

- Veritabanı/cache data klasörleri (`docker/mysql*`, `docker/postgres`, `docker/redis`) ilk `up`'ta oluşturulur ve repoya **commit edilmez** (bkz. `.gitignore`).
- `.env` repoda tutulmaz; şablon `.env.example`'dır. Public bir ortam için parolaları mutlaka değiştir.
- Container'lar `backend` adlı tek bridge network'ünde; birbirlerine servis adıyla erişir (örn. PHP'den `mysql:3306`, `redis:6379`).

## Lisans

MIT — bkz. [LICENSE](LICENSE).
