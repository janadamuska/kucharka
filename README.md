# Naše kuchařka

Webová kuchařka na GitHub Pages. Recepty jsou v `recepty.json`, stránka je celá v `index.html`.
Oblíbené a odškrtnuté položky se ukládají jen v telefonu.

## Jak zapsat recept

`recepty.json` je seznam receptů v tomto tvaru:

```json
{
  "id": "r-nazev-bez-diakritiky",
  "title": "Název",
  "category": "Pečivo",
  "tools": ["Domácí pekárna", "Trouba"],
  "prep": "20 minut", "cook": "30 minut", "time": "50 minut",
  "portions": 12, "portionsLabel": "Kusy",
  "machine": { "program": "1", "crust": "střední", "size": "1000 g" },
  "tags": ["hladká mouka", "vejce"],
  "ingredients": [
    { "group": "Těsto", "items": ["500 g hladké mouky", "2 vejce", "sůl"] }
  ],
  "steps": ["První krok.", "Druhý krok."],
  "note": "Naše poznámka.",
  "url": "https://původní-recept"
}
```

- `id` začíná `r-`, je jedinečné a později se nemění, protože na něm závisí oblíbené.
- `category`: Hlavní jídla, Polévky, Přílohy, Saláty, Pečivo, Dezerty, Nápoje nebo Ostatní.
- `tools`: spotřebiče s ikonkou, zatím Domácí pekárna, Trouba, Sporák, Horkovzdušná fritéza, Pomalý hrnec a Robot. Nový spotřebič potřebuje ikonku v `TOOLS` v `index.html`.
- `machine`: jen u receptů pro pekárnu.
- `tags`: suroviny pro filtr, v 1. pádě a pokaždé stejně napsané. Sůl, cukr a vodu vynechat.
- `portions` vynechat, když je recept neuvádí. Appka pak násobí celý recept. `portionsLabel` je popisek místo „Porce“.
- Množství patří na začátek suroviny a na každém řádku je jen jedno. Výjimkou je „nebo“: „21 g čerstvého droždí nebo 7 g sušeného“.
- Postup je vždy v krátkých krocích po sobě, jedna činnost na krok.
- Co zdroj neuvádí, vynechat. Nic nevymýšlet a zachovat přesná množství. Bez reklam a vyprávění.
