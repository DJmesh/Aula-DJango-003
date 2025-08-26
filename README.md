# Django – Aula 3: API com Django REST Framework + Swagger (drf-yasg) e Endpoints Personalizados

Na Aula 1/2 você criou o projeto **blog**, o app **core** e a parte web (List/Detail e forms).  
Nesta Aula 3, vamos:

- Instalar e configurar o **Django REST Framework (DRF)**.
- Expor uma API para o modelo `Post` (CRUD via `ViewSet` + `Router`).
- Adicionar **Swagger UI** com **drf-yasg** (documentação interativa).
- Criar **endpoints personalizados** (ex.: publicar/unpublish e estatísticas).
- (Opcional) Adicionar paginação, filtro, ordenação e busca simples.

> Ao final, você terá uma API REST navegável com docs interativas e endpoints customizados.

---

## 📦 Instalação

No **ambiente virtual** do projeto (mesma raiz da Aula 1/2):

```bash
pip install djangorestframework drf-yasg
```

Adicione ao seu `requirements.txt`:

```
Django>=5.0,<6.0
djangorestframework>=3.15
drf-yasg>=1.21
```

---

## ⚙️ Configuração no `settings.py`

Abra `src/blog/blog/settings.py` e inclua os apps:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # Terceiros
    'rest_framework',
    'drf_yasg',

    # Apps do projeto
    'core',
]
```

### 1) Config de REST Framework (opcional mas recomendado desde já)

```python
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 10,
    "DEFAULT_FILTER_BACKENDS": [
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],
    # Em produção, você configurará autenticação/permisoes aqui
    # "DEFAULT_AUTHENTICATION_CLASSES": [
    #     "rest_framework.authentication.SessionAuthentication",
    #     "rest_framework_simplejwt.authentication.JWTAuthentication",
    # ],
    # "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticatedOrReadOnly"],
}
```

> Para foco didático, vamos manter permissões abertas nas views, mas o lugar correto de endurecer é aqui.

---

## 🧱 Serializer do `Post`

Crie `src/blog/core/serializers.py`:

```python
from rest_framework import serializers
from .models import Post

class PostSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ["id", "title", "slug", "content", "is_published", "created_at", "updated_at"]
        read_only_fields = ["id", "created_at", "updated_at"]
```
---

## 🚦 Views da API (ViewSet + endpoints personalizados)

Para separar bem do site “HTML”, criaremos um arquivo `api.py` no app `core`:

Crie `src/blog/core/api.py`:

```python
from django.db.models import Count
from rest_framework import viewsets, permissions, status
from rest_framework.decorators import action
from rest_framework.response import Response

from .models import Post
from .serializers import PostSerializer

class PostViewSet(viewsets.ModelViewSet):
    """
    CRUD de posts.
    - GET     /api/posts/          -> list
    - POST    /api/posts/          -> create
    - GET     /api/posts/{id}/     -> retrieve
    - PUT     /api/posts/{id}/     -> update
    - PATCH   /api/posts/{id}/     -> partial_update
    - DELETE  /api/posts/{id}/     -> destroy

    Extras (personalizados):
    - GET     /api/posts/stats/                -> estatísticas
    - PATCH   /api/posts/{id}/publish/         -> publicar
    - PATCH   /api/posts/{id}/unpublish/       -> despublicar
    """
    queryset = Post.objects.all()
    serializer_class = PostSerializer
    permission_classes = [permissions.AllowAny]  # didático; troque em produção

    # Filtros simples (search/ordering) a partir do REST_FRAMEWORK
    search_fields = ["title", "slug", "content"]
    ordering_fields = ["created_at", "updated_at", "title"]
    ordering = ["-created_at"]

    @action(detail=False, methods=["get"])
    def stats(self, request, *args, **kwargs):
        """
        Estatísticas simples da coleção de Posts.
        Ex.: total, publicados, rascunhos.
        """
        total = Post.objects.count()
        publicados = Post.objects.filter(is_published=True).count()
        rascunhos = total - publicados
        latest = Post.objects.order_by("-created_at").values("id", "title", "slug", "is_published", "created_at")[:5]
        return Response(
            {
                "total": total,
                "publicados": publicados,
                "rascunhos": rascunhos,
                "ultimos_5": list(latest),
            }
        )

    @action(detail=True, methods=["patch"])
    def publish(self, request, pk=None, *args, **kwargs):
        """Publica um post (is_published=True)."""
        post = self.get_object()
        post.is_published = True
        post.save(update_fields=["is_published"])
        return Response({"status": "published", "id": post.id}, status=status.HTTP_200_OK)

    @action(detail=True, methods=["patch"])
    def unpublish(self, request, pk=None, *args, **kwargs):
        """Despublica um post (is_published=False)."""
        post = self.get_object()
        post.is_published = False
        post.save(update_fields=["is_published"])
        return Response({"status": "unpublished", "id": post.id}, status=status.HTTP_200_OK)
```
---

## 🛣️ URLs da API + Swagger

Abra `src/blog/blog/urls.py` e adicione a área da API e dos docs.  
Usaremos um `DefaultRouter` para o `PostViewSet` e configuraremos o **drf-yasg**:

```python
from django.contrib import admin
from django.urls import path, include
from rest_framework.routers import DefaultRouter

# API
from core.api import PostViewSet

# Swagger (drf-yasg)
from drf_yasg.views import get_schema_view
from drf_yasg import openapi
from rest_framework import permissions

router = DefaultRouter()
router.register(r'posts', PostViewSet, basename='post')

schema_view = get_schema_view(
    openapi.Info(
        title="Blog API",
        default_version='v1',
        description="API de Posts do Blog (Aula 3)",
        terms_of_service="https://www.example.com/terms/",
        contact=openapi.Contact(email="dev@example.com"),
        license=openapi.License(name="MIT"),
    ),
    public=True,
    permission_classes=(permissions.AllowAny,),
)

urlpatterns = [
    path('admin/', admin.site.urls),

    # Site HTML (Aulas 1/2)
    path('', include('core.urls')),

    # API (Aula 3)
    path('api/', include(router.urls)),

    # Swagger UI e ReDoc
    path('api/docs/', schema_view.with_ui('swagger', cache_timeout=0), name='schema-swagger-ui'),
    path('api/redoc/', schema_view.with_ui('redoc', cache_timeout=0), name='schema-redoc'),
    path('api/schema.json', schema_view.without_ui(cache_timeout=0), name='schema-json'),
]
```
---

## 🧪 Testes rápidos (curl/httpie/Postman)

### 1) Listar posts (com paginação)
```bash
curl http://127.0.0.1:8000/api/posts/
```

### 2) Criar post
```bash
curl -X POST http://127.0.0.1:8000/api/posts/   -H "Content-Type: application/json"   -d '{"title":"Post via API","slug":"post-via-api","content":"Olá API!","is_published":false}'
```

### 3) Publicar post (endpoint customizado)
```bash
curl -X PATCH http://127.0.0.1:8000/api/posts/1/publish/
```

### 4) Estatísticas
```bash
curl http://127.0.0.1:8000/api/posts/stats/
```

> Dica: abra **`/api/docs/`** no navegador para testar tudo via Swagger UI.

---

## 🔍 Busca e ordenação

Graças às configs do `REST_FRAMEWORK`, você já pode:

- **Buscar** por termo:
  - `GET /api/posts/?search=primeiro`
- **Ordenar** por campo:
  - `GET /api/posts/?ordering=title`
  - `GET /api/posts/?ordering=-created_at`

---

## 🔒 (Opcional) Permissões e autenticação

Para aulas futuras, inclua:

- `DEFAULT_PERMISSION_CLASSES` como `IsAuthenticatedOrReadOnly`.
- Autenticação via sessão ou JWT (ex.: `djangorestframework-simplejwt`).

Exemplo de endurecimento direto no `ViewSet`:

```python
from rest_framework.permissions import IsAuthenticatedOrReadOnly

class PostViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticatedOrReadOnly]
    ...
```
---

## ✅ Checklist da Aula 3

- [ ] `djangorestframework` e `drf-yasg` instalados e no `settings.py`
- [ ] `PostSerializer` criado
- [ ] `PostViewSet` com CRUD + `stats/publish/unpublish`
- [ ] `DefaultRouter` e rotas adicionadas em `blog/urls.py`
- [ ] Swagger UI em `/api/docs/` e ReDoc em `/api/redoc/`
- [ ] Testes com `curl`/Swagger funcionando

---

## 🧭 Próximos passos (Aula 4 – teaser)

- Autenticação e autorização (SessionAuth / JWT).
- Permissões por ação (`get_permissions`).
- Versionamento da API (`v1/`, `v2/`).
- Filtros avançados com `django-filter`.
- Throttling e caching.

---

## 📚 Referências

- DRF: https://www.django-rest-framework.org/
- ViewSets e Routers: https://www.django-rest-framework.org/api-guide/viewsets/
- Filters/Search/Ordering: https://www.django-rest-framework.org/api-guide/filtering/
- drf-yasg (Swagger): https://github.com/axnsan12/drf-yasg
