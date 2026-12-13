# Seraphiel Nexus Archive search

Searches an OpenAI vector store directly (`POST /v1/vector_stores/{vector_store_id}/search`) and returns the matching source passages word for word to the AI model, as `{"passages": [...]}`. No second model call; file names and file ids are not passed on.

Settings: OpenAI API key that owns the vector store, the vector store id, and the number of passages per search (1 to 50, default 20).

Import in TypingMind with this URL:

    https://github.com/VMrandy/plugin-seraphiel-archive-search
