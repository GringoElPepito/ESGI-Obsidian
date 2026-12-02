# Etape 1

# Etape 2

|   |   |   |
|---|---|---|
|db.name|"orion"||
|db.statement|"SELECT id, doc_id, team, title, content, distance FROM public.search_documents(%s::vector(768), %s)"||
|db.system|"postgresql"||
|db.user|"orion"||
|net.peer.name|"postgres"||
|net.peer.port|5432|
