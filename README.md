# GC57 – Metodo di fattorizzazione e applicazioni crittografiche

## Indice
- [Profilo](#profilo)
- [Il metodo GC57](#il-metodo-gc57)
- [Applicazioni crittografiche](#applicazioni-crittografiche)
- [Nota importante](#nota-importante)
- [Risorse e approfondimenti](#risorse-e-approfondimenti)

---

## Profilo

Mi chiamo **Claudio Govi**.  
Da anni mi dedico, in modo indipendente, allo studio della fattorizzazione dei semiprimi e delle sue potenzialità applicative in ambito crittografico.

---

## Il metodo GC57

**GC57** è un algoritmo originale in grado di fattorizzare **grandi semiprimi in modo immediato**, indipendentemente dalla loro dimensione.

Il metodo:
- non utilizza approcci probabilistici;
- non si basa su euristiche;
- non richiede calcoli computazionalmente intensivi.

GC57 sfrutta **relazioni numeriche** individuate attraverso un approccio **logico-sperimentale**, sviluppato al di fuori della letteratura accademica tradizionale.

I fattori dei semiprimi vengono determinati con rapidità, consentendo la **generazione controllata di chiavi crittografiche**.

---

## Applicazioni crittografiche

Sulla base del metodo GC57 ho sviluppato un **sistema a chiave simmetrica indipendente dalla chiave di cifratura**, che consente:

- la generazione controllata di semiprimi di grandi dimensioni (fino a decine di migliaia di bit);
- l’estrazione immediata dei fattori, dai quali viene derivata la chiave di cifratura;
- la cifratura e decifratura di file e messaggi;
- l’inclusione di **dati accessori** (ad esempio allegati) all’interno del file cifrato.

L’implementazione è realizzata in **Python**, con particolare attenzione a:

- gestione di grandi numeri interi;
- uso controllato di hash crittografici;
- semplicità operativa e trasparenza del processo.

---

## Nota importante

Il metodo **GC57** non si fonda su modelli accademici consolidati, ma su un **impianto logico originale**, sviluppato e verificato empiricamente.

I programmi di crittografia realizzati:
- non hanno finalità commerciali;
- sono strumenti **dimostrativi**;
- hanno lo scopo di mostrare in modo pratico l’efficacia del metodo di fattorizzazione.

---

## Risorse e approfondimenti

### Documentazione su Zenodo

- 📄 **Saggio introduttivo**  
  https://zenodo.org/records/15640331

- 📄 **Approfondimento tecnico sul metodo GC57**  
  https://zenodo.org/records/15742011

- 📄 **Estensione ai contenitori modulari**  
  https://zenodo.org/records/15809129

- 📄 **Architettura GC57-3P**  
  https://zenodo.org/records/17997907

### Autore

- **ORCID**: https://orcid.org/0009-0005-9020-0691
