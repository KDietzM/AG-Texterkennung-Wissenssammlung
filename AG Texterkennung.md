---
type: slide
slideOptions:
  transition: slide
---

# AG Texterkennung
## Evaluation von OCR-Ergebnissen
### 06.03.2026

---

## Character Error Rate
![](https://radosgw.public.os.wwu.de/pad/uploads/ea265623-dd27-47bc-82cd-08c2f2ef627f.png)


https://ocr-d.de/en/spec/ocrd_eval.html#cer-and-wer

---

## Levenshtein-Distanz

![](https://radosgw.public.os.wwu.de/pad/uploads/d4dfe051-5963-4a67-87dc-3bb2f89b9266.png)

https://ocr-d.de/en/spec/ocrd_eval.html#cer-and-wer

---

## Accuracy

![](https://radosgw.public.os.wwu.de/pad/uploads/4293482e-6cea-48f3-ad35-090a5ea641c0.png)
https://en.wikipedia.org/wiki/Accuracy_and_precision

- EScriptorium gibt für seine Modelle die Accuracy an (die auch auf Grundlage der Levenshtein-Distanz berechntet wird)
- CER und Accuracy sind invers proportional zueinander
- https://escriptorium.readthedocs.io/en/latest/train/#accuracy-and-errors

---

## Metriken in EScriptorium und Transkribus
- Beim Training von Modellen berechnet Transkribus den CER-Wert für ein Test-Set
- EScriptorium gibt für jedes zur Verfügung stehende Modell einen Accuracy-Wert an
- Beim Modell-Training wird der Accuracy-Wert für ein Test-Set berechnet

---

## Praktisches Vorgehen

- Ground Truth erstellen

    - manuelle, zeilengenaue Transkription
    - z.B. in Transkribus oder EScriptorium
- Texterkennung für den Datensatz durchführen
- Texterkannte Daten auf die korrekte Anordnung der Text-Regions prüfen
- Export der Daten als .txt
- Automatischer Vergleich beider Dateien und Berechnung des CER-Werts z.B. unter Nutzung von **jiwer** (https://pypi.org/project/jiwer/)