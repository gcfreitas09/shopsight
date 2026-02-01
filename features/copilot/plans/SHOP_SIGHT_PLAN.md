# ShopSight — Plano MVP

Resumo do MVP
- Nome: ShopSight
- Função: usuário envia uma imagem (ou PDF/CSV) contendo um objeto/acessório; o sistema identifica o produto na imagem usando a API da OpenAI (modelo com visão), extrai nome/keywords e retorna links de onde o produto pode ser comprado.
- UI minimal: área central de arrastar/selecionar arquivo, botão verde “Analisar”, resultados em lista abaixo com links e preço quando disponível. Menu no canto superior direito para cadastro/login via Supabase Auth.

Arquitetura
- Frontend: React (Vite) + TailwindCSS
- Backend: Serverless (Vercel, Supabase Functions ou Netlify Functions) com endpoint /api/analyze
- Storage/Auth/DB: Supabase (Storage para arquivos, Auth para usuários, Postgres para histórico)
- IA (visão): OpenAI (modelo com visão; usar Responses/Chat que aceite input_image)
- Busca de produto: SerpAPI (Google Shopping) ou Bing Shopping; integrações futuras com Amazon/eBay APIs

Fluxo
1. Upload → arquivo salvo no Supabase Storage (URL pública ou signed URL)
2. Frontend chama /api/analyze com fileUrl
3. Backend pede ao OpenAI para identificar produto e retornar JSON com {name, keywords, confidence}
4. Backend consulta SerpAPI/Bing com keywords, formata resultados e retorna ao frontend
5. Frontend mostra lista de links; opcional: salvar histórico no Supabase

Supabase — esquema mínimo
```sql
create table users (
  id uuid primary key,
  email text unique,
  created_at timestamptz default now()
);

create table analyses (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references users(id),
  file_url text not null,
  extracted_keywords jsonb,
  results jsonb,
  created_at timestamptz default now()
);
```

Frontend — componentes principais
- Área de upload/drag & drop
- Botão "Analisar" (verde)
- Lista de resultados (title, link, price, source)
- Menu superior direito: Entrar / Cadastrar (Supabase Auth)

Backend — /api/analyze (resumo)
- Recebe fileUrl
- Chama OpenAI para extrair nome/keywords do produto (retornar JSON)
- Chama SerpAPI (ou Bing) para obter links de compra
- Formata e retorna resultados

Integrações e custo
- OpenAI: custo por análise de imagem; usar parsing estrito em JSON
- SerpAPI/Bing: custo por pesquisa; Amazon/eBay requerem conta afiliada

Privacidade
- Informar usuário sobre armazenamento de imagens
- Oferecer exclusão automática/retenção curta se desejar

Roadmap curto
1. Setup repo, Vite + Tailwind, configurar Supabase
2. Upload + storage + frontend
3. /api/analyze com OpenAI (mock primeiro)
4. Integrar SerpAPI e mostrar resultados
5. Auth e histórico

Arquivos de exemplo incluídos: src/components/UploadAnalyze.tsx e api/analyze.js
