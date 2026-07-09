# askflow-task-manager

Piattaforma web per gestione attività personali e di piccoli team.

## Overview

# Product Requirements Document (PRD)  
## Project: askflow-task-manager

---

## 1. Project Overview

**askflow-task-manager** è una piattaforma web progettata per la gestione efficiente delle attività personali e dei piccoli team. L’obiettivo è fornire uno strumento centralizzato che consenta agli utenti di organizzare task, scadenze e collaborazioni, superando la frammentazione attuale dovuta all’uso di molteplici strumenti separati per attività, comunicazioni e gestione delle scadenze. La piattaforma mira a offrire un’esperienza semplice, intuitiva e scalabile, adatta sia a singoli utenti che a team strutturati.

---

## 2. Goals & Success Metrics

### Obiettivi

- Centralizzare la gestione di task, scadenze e collaborazione per utenti singoli e team.
- Migliorare la visibilità e il controllo sulle attività in corso e completate.
- Facilitare la comunicazione e la collaborazione tra membri del team.
- Garantire sicurezza, scalabilità e facilità d’uso.

### Success Metrics (KPI)

- **Adozione**: ≥ 10.000 utenti registrati entro il primo anno.
- **Utilizzo**: ≥ 1.000 utenti attivi contemporanei senza degrado delle performance.
- **Collaborazione**: ≥ 70% dei team attivi con almeno 3 membri che collaborano su task condivisi.
- **Completamento task**: ≥ 90% dei task creati vengono completati o aggiornati.
- **Notifiche**: ≥ 99% delle notifiche recapitate entro 5 secondi dall’evento.
- **Sicurezza**: 0 incidenti di sicurezza noti (data breach, privilege escalation).
- **Performance**: Tempo di risposta API < 300ms (95° percentile) per operazioni standard.

---

## 3. Target Users

### 3.1. Utenti Singoli

- Gestione di task personali, scadenze e priorità.
- Visualizzazione delle proprie attività e notifiche.
- Personalizzazione del profilo.

### 3.2. Team di Lavoro

- Collaborazione su task condivisi.
- Assegnazione e monitoraggio delle attività tra membri.
- Gestione di ruoli e permessi all’interno del team.

### 3.3. Amministratori

- Gestione globale di utenti, team e permessi.
- Accesso agli audit log e configurazioni di piattaforma.
- Supervisione della sicurezza e delle policy di sistema.

---

## 4. Core Features

### 4.1. Gestione Utenti

- **Registrazione e Autenticazione**
  - Accesso tramite email e password.
  - Gestione sicura delle password (hashing, reset tramite link temporaneo).
  - Sessioni sicure con token e scadenza configurabile.
- **Gestione Profilo**
  - Modifica dati personali (nome, email, avatar).
  - Visualizzazione e gestione dispositivi attivi.
- **Ruoli e Permessi**
  - Ruoli: Amministratore, Team Leader, Membro del team, Utente singolo.
  - Permessi granulari sia a livello globale che di team.
  - Policy backend per enforcement dei permessi.

### 4.2. Gestione Team

- **Creazione e Modifica Team**
  - Solo Amministratori e Team Leader possono creare team.
  - Definizione di nome, descrizione, responsabile.
- **Gestione Membri**
  - Invito tramite email o assegnazione diretta.
  - Rimozione membri, gestione ruoli interni.
  - Un utente può appartenere a più team (relazione N:N).
- **Archiviazione Team**
  - Possibilità di archiviare team non più attivi senza cancellazione definitiva.
- **Visualizzazione Attività Team**
  - Dashboard dei task relativi ai team di appartenenza.

### 4.3. Gestione Task

- **CRUD Task**
  - Creazione, modifica, eliminazione task.
  - Assegnazione task a uno o più utenti.
- **Stato e Priorità**
  - Stati: Da fare, In corso, Completato.
  - Priorità: Bassa, Media, Alta.
- **Scadenze**
  - Impostazione e modifica delle date di scadenza.
- **Filtri e Ricerca**
  - Filtri per stato, priorità, assegnatario, team.
- **Storico Modifiche**
  - Tracciamento di tutte le modifiche (creazione, update, cambio stato/priorità, assegnatario, scadenza).

### 4.4. Collaborazione

- **Commenti**
  - Possibilità di commentare ogni task.
  - Modifica ed eliminazione dei propri commenti.
- **Notifiche Multi-Canale**
  - In-app: aggiornamenti in tempo reale (assegnazione, commenti, cambi stato).
  - Email: inviti, assegnazioni, scadenze imminenti, eventi rilevanti.
  - Push notification: previste per release mobile futura.
- **Storico Eventi**
  - Audit log dettagliato per task, team, utenti, commenti.

### 4.5. Dashboard & Statistiche

- **Dashboard Personale**
  - Visualizzazione task personali e assegnati.
  - Statistiche di completamento (task completati, in corso, scaduti).
- **Dashboard Team**
  - Visualizzazione task e performance del team.
  - Statistiche aggregate per team leader e amministratori.

### 4.6. API REST

- **API RESTful**
  - Tutte le funzionalità accessibili tramite API REST (JSON).
  - Endpoint principali: /tasks, /teams, /notifications, /users.
  - Rate limiting e throttling.
  - Documentazione OpenAPI/Swagger.

---

## 5. Technical Architecture

### 5.1. Stack Tecnologico

- **Backend**: Laravel (PHP)
- **Frontend**: Vue.js (SPA)
- **Database**: MySQL
- **Cache & Code**: Redis
- **Containerizzazione**: Docker

### 5.2. Componenti Principali

- **API Layer**: RESTful, autenticazione tramite token (JWT o Laravel Sanctum).
- **Frontend SPA**: Vue.js, comunicazione tramite API.
- **Notifiche**: Sistema centralizzato con code asincrone (Redis) per invio email e notifiche in-app.
- **Gestione Task & Team**: Modelli relazionali con policy di accesso.
- **Audit Log**: Tracciamento eventi chiave su task, team, utenti, commenti.
- **Rate Limiting**: Middleware API con Redis per throttling.

### 5.3. Modelli Dati Principali (Schema semplificato)

- **User**
  - id, nome, email, password_hash, ruolo, stato, created_at, updated_at
- **Team**
  - id, nome, descrizione, responsabile_id, stato, created_at, updated_at
- **TeamUser** (pivot N:N)
  - id, team_id, user_id, ruolo_team, stato
- **Task**
  - id, titolo, descrizione, team_id, stato, priorità, scadenza, created_by, updated_by, created_at, updated_at
- **TaskAssignee** (pivot N:N)
  - id, task_id, user_id
- **Comment**
  - id, task_id, user_id, testo, created_at, updated_at
- **Notification**
  - id, user_id, tipo, canale, payload, letto, created_at
- **AuditLog**
  - id, user_id, entity_type, entity_id, operation, old_value, new_value, created_at

---

## 6. Non-Functional Requirements

### 6.1. Performance

- Tempo di risposta API < 300ms (95° percentile).
- Supporto a 1.000 utenti contemporanei.
- Gestione di team fino a 200 membri e migliaia di task/notifiche giornaliere.

### 6.2. Scalabilità

- Architettura containerizzata (Docker) per scalabilità orizzontale.
- Redis per caching, code e rate limiting.
- Possibilità di load balancing.

### 6.3. Sicurezza

- Autenticazione sicura (email/password, token API).
- Password hashate (bcrypt/argon2), controllo password compromesse.
- Reset password tramite link temporaneo.
- Scadenza automatica token/sessioni, revoca su logout o sospetto accesso.
- Protezione CSRF, XSS, SQL Injection.
- Validazione backend di tutti gli input.
- Log accessi e operazioni sensibili.
- Rate limiting su endpoint critici.
- Possibilità futura di MFA e OAuth2.

### 6.4. Affidabilità

- Audit log per tutte le operazioni rilevanti.
- Backup periodici del database.
- Monitoraggio errori e notifiche automatiche per incidenti.

### 6.5. Usabilità

- Interfaccia responsive (desktop, tablet, mobile).
- UX/UI semplice e intuitiva.
- Accessibilità (WCAG 2.1 AA).

---

## 7. Out of Scope (v1)

- Applicazioni mobile native (solo web e responsive).
- Integrazione con provider OAuth2 (Google, Microsoft, ecc.).
- Notifiche push (previste per release mobile futura).
- Integrazione con strumenti esterni (Slack, Trello, ecc.).
- Gestione avanzata di workflow (es. automazioni, dipendenze tra task).
- Marketplace di plugin o estensioni.
- Reportistica avanzata/esportazione dati.
- MFA obbligatorio (solo in roadmap).

---

## 8. Open Questions

- Quali provider di email saranno utilizzati per le notifiche (SendGrid, Amazon SES, ecc.)?
- Quale sistema di gestione dei log sarà adottato per audit e monitoraggio (ELK, Sentry, ecc.)?
- Quale soluzione di hosting/container orchestration (Kubernetes, Docker Compose, ecc.) sarà scelta per la produzione?
- Quali policy di retention per audit log e notifiche saranno applicate?
- Saranno previsti limiti configurabili per task/team per singolo utente/organizzazione?
- Quale strategia di backup e disaster recovery sarà implementata?
- Quali metriche di monitoraggio saranno disponibili per amministratori di sistema?

---

**Nota:** Questo documento guida la progettazione e lo sviluppo della piattaforma askflow-task-manager. Tutte le modifiche sostanziali dovranno essere valutate e approvate dal team di prodotto e architettura.