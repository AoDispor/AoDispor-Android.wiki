# Registo/Pedido de mensagem com password

    POST http://dev.api.aodispor.pt/users/register
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Content-Type: application/json
    {
         "telephone": "+351 912461135"
    }

# Pedir o objecto do utilizador

    GET http://dev.api.aodispor.pt/users/me
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Authorization Basic [o que for]

# Fazer update do objecto do utilizador

NOTA: neste caso apenas para adicionar o código postal

    POST http://dev.api.aodispor.pt/users/me
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Authorization Basic [o que for]
    Content-Type: application/json
    {
    	"postal_code": "1111-111"
    }

# Pedir o perfil do utilizador

    GET http://dev.api.aodispor.pt/users/me/profile
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Authorization Basic [o que for]

# Fazer update do perfil do utilizador

    POST http://dev.api.aodispor.pt/users/me/profile
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Authorization Basic [o que for]
    Content-Type: application/json
    {
    	"...": "....-..."
    }

# Fazer upload do avatar do utilizador

    PUT http://dev.api.aodispor.pt/users/me/profile/avatar
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]
    Authorization Basic [o que for]

# Pesquisa 

    GET http://dev.api.aodispor.pt/profiles/search
    API-Authentication 4bsHGsYeva6eud8VsLiKEVVQYQEgmfCafwtuNrhuFYFcPjxWnT[YYYYMMDD]

