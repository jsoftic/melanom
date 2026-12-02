# Plan verzije 2 – odluke donesene prije evaluacije

Verzija 1 bila je razvojna: prag biran točno na 90 % osjetljivosti na validaciji na testu je dao 84 %, a na HIBA-i je osjetljivost znatno pala (pomak domene).

## Isto kao u verziji 1 (namjerno se ne mijenja)
- Podjela HAM10000: po lesion_id, 70/15/15, stratificirano po melanomu, seed 42.
- Treniranje: ResNet-18 (ImageNet), fc 512→2, cijela mreža, Adam lr 1e-4, batch 32, 10 epoha, težine klasa iz treninga,
  ista augmentacija (RandomResizedCrop 0,7–1,0, H/V flip, rotacija ±30°, blagi ColorJitter, bez grayscale),
  val/test obrada Resize(256)+CenterCrop(224); spremanje epohe s najboljim val AUC-om.
- Izvješćivanje po slici (uobičajeno za ove skupove podataka).

## Novo u verziji 2
- **Prag s rezervom:** na validaciji se bira najviši prag uz osjetljivost ≥ **95 %** (umjesto 90 %), da na novim podacima ostane oko 90 %.
  Za usporedbu se izvješćuje i prag 0,5. Prag se sprema u `prag.json` i ne mijenja nakon pogleda na test.

## Glavni ishod
Osjetljivost, specifičnost, preciznost, F1, balanced accuracy i AUC na HAM10000 testu uz zaključani prag.

## Sekundarni ishodi
- HIBA (dermatoskopske slike): isti model i prag; po tipu kože (I–II, III–IV, nema podatka).
- **Lokalna prilagodba praga odluke na HIBA-i:** pacijenti (patient_id) podijeljeni 50/50 (stratificirano po tome ima li pacijent melanom, seed 42);
  na prvoj polovici prag istim pravilom (osjetljivost ≥ 95 %), na drugoj usporedba HAM praga i lokalnog praga.
- **Grad-CAM:** kvalitativno, po 4 slike iz HAM testa i HIBA-e (pogođeni melanomi, propušteni melanomi, lažne uzbune), odabrane sa seed 42 – gleda li model leziju ili rub, dlake, mjerilo.
- **BCN20000 – završni neovisni test** (prije nije otvaran): isključiti „Melanoma metastasis” i slike bez dijagnoze; EDA samo na metapodacima;
  evaluacija se pokreće **jednom**, na kraju, s istim modelom i pragom.
