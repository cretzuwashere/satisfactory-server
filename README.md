# Satisfactory – server dedicat în Docker

Server dedicat de **Satisfactory** care rulează complet în Docker, pe baza imaginii
[robtme/satisfactory-server](https://github.com/robtme/satisfactory-server) (fostă `wolveix/satisfactory-server`).

Pe server trebuie instalate doar Docker și Git. La prima pornire containerul descarcă singur jocul de pe Steam
(nu cere cont de Steam), iar la fiecare pornire caută actualizări.

| Fișier           | Rol                                                                    |
|------------------|------------------------------------------------------------------------|
| `compose.yaml`   | definiția containerului (imagine, porturi, setări)                     |
| `.env.example`   | șablon cu toate setările, explicate                                    |
| `.env`           | setările tale, cu parole – îl creezi pe server, **nu** ajunge pe GitHub |
| `data/`          | jocul, salvările, backup-urile, logurile – apare la prima pornire, nu ajunge pe GitHub |

## Pornire rapidă (Linux)

```bash
git clone https://github.com/cretzuwashere/satisfactory-server.git
cd satisfactory-server
cp .env.example .env
nano .env                    # pune cel puțin SERVERADMINPASSWORD
docker compose up -d
docker compose logs -f       # Ctrl+C iese din loguri, serverul rămâne pornit
```

Deschide porturile de mai jos. Serverul e gata când `docker compose ps` arată `(healthy)`.
Prima pornire durează cât descărcarea jocului (~3 GB).

> Merge și fără `.env`, dar atunci serverul nu are proprietar: **primul om care îl adaugă în joc devine admin**.
> Pune `SERVERADMINPASSWORD` înainte de prima pornire.

## Cerințe

- **Procesor x86-64** (Intel/AMD). Nu merge pe ARM: Raspberry Pi, Oracle Ampere, AWS Graviton.
- **8 GB RAM**; 16 GB pentru fabrici mari sau peste 4 jucători.
- **~10 GB liberi** pe disc.
- Docker Engine cu Compose v2. Pe Ubuntu/Debian:

  ```bash
  curl -fsSL https://get.docker.com | sudo sh
  sudo usermod -aG docker $USER   # apoi deloghează-te și loghează-te din nou
  ```

- Dacă `id -u` nu afișează `1000`, pune valorile tale în `PUID` și `PGID` din `.env` (nu merge `0`, adică root).

## Porturi

| Port | Protocol | Pentru                          |
|------|----------|---------------------------------|
| 7777 | **UDP**  | jocul                           |
| 7777 | **TCP**  | Server Manager (administrare)   |
| 8888 | **TCP**  | transfer de date către jucători |

Trebuie deschise **toate trei**. Dacă lipsește 8888, conectarea se blochează la intrarea în joc.

- **VPS / cloud:** deschide-le în firewall-ul din panoul furnizorului.
- **Acasă:** fă port forwarding în router către IP-ul local al serverului, cu același număr de port.
- **ufw:** Docker își publică porturile peste regulile ufw, deci de obicei nu trebuie nimic. Dacă vrei regulile explicite:

  ```bash
  sudo ufw allow 7777
  sudo ufw allow 8888/tcp
  ```

Ca să schimbi porturile, modifică `GAME_PORT` și `MESSAGING_PORT` în `.env`. Numărul trebuie să fie același
în container, pe server și în router, deci nu face redirecționare de tip 9000 → 7777.

**Alege `GAME_PORT` înainte de prima pornire.** Jocul ține setările separat pentru fiecare port: dacă îl schimbi ulterior,
serverul pornește ca nou (nume, parole și lumea activă trebuie setate din nou). Salvările nu se pierd, le încarci din Server Manager.

## Conectarea din joc

1. Meniul principal → **Server Manager** → **Add Server** → IP-ul serverului și portul `7777`.
2. Acceptă certificatul: este generat de server, deci avertismentul este normal.
3. Autentifică-te ca admin cu `SERVERADMINPASSWORD`. Dacă nu ai setat-o, jocul îți cere acum un nume și o parolă de admin.
4. Creează o lume nouă din **Create Game** sau încarcă o salvare de pe PC din **Manage Saves**.
5. **Join Game**. Prietenii adaugă același IP și port și folosesc parola din `SERVERPASSWORD`.

Până când creezi sau încarci o lume, serverul e pornit, dar nu ai în ce intra.

`SERVERADMINPASSWORD`, `SERVERNAME` și `SERVERPASSWORD` se aplică **doar la prima pornire**. Ulterior le schimbi din Server Manager.

## Comenzi utile

```bash
docker compose ps            # stare
docker compose logs -f       # loguri
docker compose restart       # repornire + actualizarea jocului + backup
docker compose down          # oprire (salvările rămân în data/)
docker compose up -d         # pornire / aplicarea modificărilor din .env
docker stats satisfactory-server   # RAM și CPU folosite
```

**Actualizarea repo-ului pe server:**

```bash
git pull && docker compose up -d
```

**Actualizarea jocului:** `docker compose restart`. Serverul și jucătorii trebuie să aibă aceeași versiune, deci repornește-l după fiecare update al jocului.
Se poate automatiza zilnic la 05:00 cu `crontab -e` (schimbă calea):

```cron
0 5 * * * cd /home/USER/satisfactory-server && docker compose restart
```

## Salvări și backup

- Salvările active: `data/saved/server/`
- Backup-uri: `data/backups/`, câte un folder la fiecare pornire dacă salvările s-au schimbat (ultimele 10, din `BACKUPLIMIT`)

Backup-urile stau pe același disc. Copiază-le din când în când pe alt calculator:

```bash
scp -r USER@IP_SERVER:satisfactory-server/data/backups ./satisfactory-backups
```

**Restaurare:** cel mai simplu, încarcă fișierul `.sav` din backup prin **Server Manager → Manage Saves**.

**Mutare pe alt server:** `docker compose down`, copiază `data/saved/` și `.env` în noul clone, apoi `docker compose up -d`.

## Probleme frecvente

| Simptom | Cauză / rezolvare |
|---------|-------------------|
| `Your CPU model is configured as "Common KVM processor"` / `QEMU` | Mașina virtuală ascunde procesorul real. Setează tipul CPU pe `host` (Proxmox/KVM). Dacă nu poți, încearcă `VMOVERRIDE=true`, dar jocul se poate închide singur. |
| Serverul apare offline în joc | Așteaptă `(healthy)` în `docker compose ps`, apoi verifică 7777 TCP **și** UDP. |
| Se blochează la conectare | Portul 8888/TCP nu este deschis. |
| `Version mismatch` | `docker compose restart`. Dacă joci pe Experimental, pune `STEAMBETA=true`. |
| Containerul se repornește singur | Verifică memoria cu `free -h` și `docker compose logs --tail 100`. |
| `PUID/user cannot be 0 (root)` | Pune în `.env` un `PUID`/`PGID` diferit de 0, de exemplu 1000. |
| Port deja folosit | Schimbă `GAME_PORT` / `MESSAGING_PORT` în `.env`. |
