import csv
import sys

def converti_popolarita(valore):
    if valore is None:
        return None
    
    VALORESTRINGA = str(valore).strip()
    if VALORESTRINGA == "":
        return None
    
    try:
        NUMEROFLO = float(VALORESTRINGA)
        NUMEROINT = int(NUMEROFLO)
        
        if NUMEROINT < 0 or NUMEROINT > 100:
            return None
            
        return NUMEROINT
    except ValueError:
        return None

def report_qualita(totali, valide, vuote, sbagliate):
    """Punto 4: Funzione dedicata al report di qualità"""
    print(f"Righe totali analizzate:   {totali}")
    print(f"Righe VALIDE (buone):      {valide}")
    print(f"Righe con dato mancante:   {vuote}")
    print(f"Righe con dato sbagliato:  {sbagliate}")
    
    somma_controllo = valide + vuote + sbagliate
    print(f"Somma di controllo:       {somma_controllo}")
    if somma_controllo == totali:
        print("-> Verifica superata: I conti tornano perfettamente.")
    else:
        print(" ATTENZIONE: I conti non tornano!")

def analizza_dataset(nome_file):
    TOTALIRIGHE = 0
    BUONE = 0
    VUOTE = 0
    SBAGLIATE = 0
    BRANI = []

#gestione file non trovato
    try:
        with open(nome_file, mode='r', encoding='utf-8') as f:
            PULITE = (linea.rstrip(';\n\r') for linea in f)
            LETTORE = csv.DictReader(PULITE, delimiter=',')
            
            for riga in LETTORE:
                TOTALIRIGHE += 1
                valore_pop = riga.get('popularity')
                
                if valore_pop is None or valore_pop.strip() == "":
                    VUOTE += 1
                else:
                    risultato = converti_popolarita(valore_pop)
                    if risultato is not None:
                        BUONE += 1
                        riga['popularity'] = risultato
                        BRANI.append(riga)
                    else:
                        SBAGLIATE += 1
                        
    except FileNotFoundError:
        print(f"Errore: File '{nome_file}' non trovato. Controlla il nome e la cartella corrente.")
        sys.exit(1)

    report_qualita(TOTALIRIGHE, BUONE, VUOTE, SBAGLIATE)
    return BRANI

if __name__ == "__main__":
    print("--- 1. TEST DELLA FUNZIONE CONVERTI_POPOLARITÀ ---")
    prove = ["57", "57.0", "", None, "abc", "101", "-5"]
    for p in prove:
        print(f"Input: {repr(p)} -> Output: {converti_popolarita(p)}")
        
#2
    brani_puliti = analizza_dataset("dataset.csv")
    
#3
    print(f"Hai salvato con successo {len(brani_puliti)} righe buone nella lista.")
    
#4#
    totale = 0
    try:
        for brano in brani_puliti:
            # Errore di battitura deliberato "populality"
            totale = totale + int(float(brano["populality"])) 
    except:
        pass
    print("Totale (con try/except generico):", totale)
#5    
    totale_corretto = 0
    # Rimuoviamo il try/except per far venire FUORI l'errore (KeyError), come richiesto dal punto 6
    for brano in brani_puliti:
        totale_corretto = totale_corretto + brano["populality"]# 6TASK
6 MISSIONE
