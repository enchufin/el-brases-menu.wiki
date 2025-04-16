## Contexto
Para evitar la duplicación visual de títulos en la interfaz, implemento la siguiente lógica:

Cuando un grupo contiene una única sección con el mismo nombre:

- Solo se muestra el título del grupo (como encabezado principal)

- Se omite el título de la sección

## Implementación
1. Estructura de Datos (carta.json)
```json
{
  "grupos": [
    {
      "id": "brasa",
      "secciones": ["a_la_brasa"]
    }
  ]
}
```

2. Manejo de Traducciones (traducciones.json)
```json
{
  "grupos": {
    "brasa": {
      "cast": "A la brasa",
      "cat": "A la brasa", 
      "eng": "Grilled"
    }
  },
  "secciones": {
    "a_la_brasa": {
      "cast": "",
      "cat": "",
      "eng": ""
    }
  }
}
```
3. Lógica de Renderizado
```jsx
// Grupo.jsx
<GrupoHeader title={translate(`grupos.${grupoId}`)}/>

// Seccion.jsx
{translate(`secciones.${seccionId}`) && <h3>{...}</h3>}
```

```jsx
// Seccion.jsx
const Seccion = ({ seccionId }) => {
  //custom hook para la traduccion mediante el context
  const { translate } = useLanguage();
  const nombreSeccion = translate(`secciones.${seccionId}`);

  return (
    <div className="seccion">
      {/* Título solo se muestra si hay texto */}
      {nombreSeccion && <h3>{nombreSeccion}</h3>}
      {/* Items... */}
    </div>
  );
};
```

## Alternativa

Para evitar añadir ID individuales para un mismo caso. Se puede colocar un mismo ID con la misma solución

```json
{
  "grupos": [
    {
      "id": "postres",
      "secciones": ["todos"]  // ← ID compartido
    },
    {
      "id": "brasa",
      "secciones": ["todos"]  // ← Mismo ID
    }
  ]
}
```

```json
{
  "secciones": {
    "todos": {  // ← Única entrada para todas las secciones vacías
      "cast": "",
      "cat": "",
      "eng": ""
    }
  }
}
```