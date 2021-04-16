# Cosa sono gli snowflakes?

Gli snowflakes sono componenti che – nel momento in cui vengono progettati – occorrono in un solo prodotto dell'ecosistema Zanichelli.

## Snowflakes di design system

Lista non esaustiva di alcuni casi che possono essere considerati snowflakes di design system:

1. Prima adozione di un componente che ragionevolmente può essere utilizzato in più di un prodotto.

### Come gestire gli snowflakes di design system

Per entrare nella repo di design-system gli snowflakes devono:

1. Essere svilupapti in StencilJS
2. Seguire la naming convention condivisa: `z-[nome prodotto]-[nome compponente]`, es: `z-myz-header`
3. Vivono nella cartella `src/snowflakes`
4. Le review vengono gestite indipendentemente dai team secondo le pratiche interne, unica condizione perché il componente entri a DS è che almeno una review venga fatta da un membro del DST DEV

## Snowflakes di prodotto

Lista non esaustiva di alcuni casi che possono essere considerati snowflakes di prodotto:

1. Una variante di un componente esistente che – per come è progettato – ragionevolmente non comparirà in altri prodotti

### Come gestire gli snowflakes di prodotto

La gestione degli snowflakes di prodotto è delegata interamente al team di prodotto che li svilupperà secondo le pratiche e con la tecnologia che crede più adatta al caso.
