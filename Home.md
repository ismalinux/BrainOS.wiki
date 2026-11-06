# Benvenuti nella Wiki ufficiale di BrainOS 🧠

Questa Wiki contiene la documentazione tecnica dettagliata per lo sviluppo, la compilazione e l'architettura interna del sistema operativo **BrainOS** a 64-bit in Rust.

## 🏛️ Architettura del Kernel
BrainOS è un sistema operativo monolitico bare-metal compilato per il target `x86_64-unknown-none`. 

### Sottosistemi Implementati:
*   **`main.rs` / `boot`:** Punto d'ingresso (`_start`) conforme alla specifica Multiboot per il caricamento sicuro da ISO.
*   **`framebuffer.rs`:** Driver grafico lineare a 64-bit (ARGB) che bypassa la vecchia modalità VGA testuale per renderizzare l'interfaccia a pixel.
*   **`input.rs`:** Driver nativo per la gestione degli scancode della tastiera PS/2.
*   **`trmnl.rs`:** Console interna (shell) con i comandi di sistema POSIX/Bash built-in integrati nativamente.
*   **`ata_pio.rs` / `cmos.rs`:** Moduli di comunicazione a basso livello con i dischi e l'orologio hardware della scheda madre.

---

## 🗺️ Roadmap di Sviluppo e Rilasci

1. **BrainOS Alpha (Versione Corrente):** Desktop grafico COSMIC simulato a pixel, console `trmnl` interattiva e doppia interfaccia di Recovery (Blu/Rossa).
2. **BrainOS v27.07 LTS (Luglio 2027):** Kernel definitivo e stabile con interfaccia utente rifinita, ottimizzata e supporto per l'installazione su disco fisso tramite VMware.
3. **BrainOS v28.08 LTS & CLI (Agosto 2028):** Rilascio della versione a lungo termine e della variante speciale solo a riga di comando (Command Line Interface).

