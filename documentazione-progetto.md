# Documentazione del Progetto: Gestione Biblioteca Scolastica

**Autore:** Cristian Coco
**Classe:** 4E
**Stato avanzamento: **Lezione 3:** Diagramma delle classi

---

## 1. Descrizione del Dominio e Obiettivi

Il sistema supporta la gestione di base di una biblioteca scolastica: consultazione del catalogo, gestione degli utenti (studenti e docenti) e registrazione di prestiti e restituzioni.

- **Contesto:** Gestione del catalogo, degli utenti e dei prestiti nella biblioteca scolastica.
- **Obiettivo principale:** Permettere la ricerca delle risorse e la registrazione/restituzione dei prestiti.

---

## 2. Requisiti del Sistema

### 2.1 Requisiti Funzionali (RF)

| ID | Requisito | Priorità |
| :--- | :--- | :--- |
| RF-01 | Ricercare una risorsa per titolo, autore o codice | Alta |
| RF-02 | Registrare un prestito verificando la disponibilità | Alta |
| RF-03 | Registrare la restituzione e aggiornare la disponibilità | Media |

### 2.2 Requisiti Non Funzionali (RNF)

| ID | Categoria | Requisito |
| :--- | :--- | :--- |
| RNF-01 | Usabilità | Interfaccia semplice e rapida da consultare |
| RNF-02 | Affidabilità | Coerenza dei dati sui prestiti attivi e sulle copie disponibili |

---

## 3. Diagramma dei Casi d'Uso
*(Da completare nella Lezione 2 con Mermaid)*

---

## 4. Diagramma delle Classi
classDiagram
    direction LR

    class UtenteBiblioteca {
        -idUtente : String
        -nome : String
        -cognome : String
        -email : String
        +getNominativo() String
    }

    class Studente {
        -matricola : String
        -classe : String
        +getMaxPrestiti() int
    }

    class Docente {
        {{DA COMPLETARE: aggiungi attributo -dipartimento e metodo +getMaxPrestiti()}}
    }

    class Libro {
        -isbn : String
        -titolo : String
        -autore : String
        -annoPubblicazione : int
        +getScheda() String
    }

    {{DA COMPLETARE: definisci la classe CopiaLibro con -codiceInventario, -stato, +isDisponibile() e +aggiornaStato(nuovoStato)}}

    class Prestito {
        -idPrestito : String
        -dataInizio : Date
        -dataScadenza : Date
        -dataRestituzione : Date
        +isInRitardo() boolean
        +registraRestituzione(data) void
    }

    class Bibliotecario {
        -idOperatore : String
        -nome : String
        {{DA COMPLETARE: aggiungi i metodi +registraPrestito(utente, copia) e +registraRestituzione(prestito)}}
    }

    UtenteBiblioteca <|-- Studente : eredita
    {{DA COMPLETARE: aggiungi ereditarietà di Docente da UtenteBiblioteca}}
    {{DA COMPLETARE: aggiungi composizione tra Libro "1" e CopiaLibro "1..*"}}
    UtenteBiblioteca "1" --> "0..*" Prestito : richiede
    {{DA COMPLETARE: collega CopiaLibro e Bibliotecario a Prestito con le rispettive molteplicità}}
---

## 5. Diagramma di Sequenza
*(Da completare nella Lezione 4 con Mermaid)*

---

## 6. Diagrammi di Componente e Deployment
*(Da completare nella Lezione 5 con Mermaid)*
