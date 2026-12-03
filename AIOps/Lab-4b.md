a durée moyenne de chaque étape de `rag` sur la dernière minute entre 1 & 1.2 :

le p95 de la durée de la gateway, par backend et par route :
- ollama - completion -> =~9.5 - 10s (Miguel) ou 0s (Julien)
- ollama - embedding -> entre 2 et 4s
- simule - completion -> 2s
- simule - embedding -> 0s

Temps transation DB =~ 0.0005s


Plus long span -> 1.25s POST sur /api/chat


Augmentation du temps retrieval
orion-rag SELECT x100 sur la durée de 5ms à 500ms