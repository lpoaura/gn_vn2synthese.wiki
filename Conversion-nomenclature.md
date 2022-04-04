# Documentation des choix faits pour le passage en synthèse 
- script : https://github.com/lpoaura/gn_vn2synthese/blob/6d21c1c1610a0d397d882991b8203e545cb49648/addons/update_synthese.sql
## Niveaux de sensibilité (champ : `id_nomenclature_sensitivity`, nomenclature `Sensibilité`)
- par défaut : diffusion à la précision maximale
- données cachées : pas de diffusion 
```sql
cast(obs.item #>> '{observers,0,hidden}' 
```
## Niveau de précision diffusion souhaitée `id_nomenclature_diffusion_level`, nomenclature `Niveau de précision diffusion`)
- taxons sensibles, règle dans la table src_lpodatas.t_c_rules_diffusion_level, récupération de la valeur
- observations cachées, restitution à la maille (cd_nomenclature : 2)
- observation invalide (refusée ou en questionnement), aucune restitution  (cd_nomenclature 4)
- tout le reste, restitution précise (cd_nomenclature 5)

# Nature d'objet géographique (champ `id_nomenclature_geo_object_nature`, nomenclature `Nature de l'objet géographique`)
- utilisation d'une table en bdd

|type_mnemonique|cd_nomenclature|mnemonique |label_default|initial_value   |
+---------------+---------------+-----------+-------------+----------------+
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |garden          |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |municipality    |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |place           |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |polygone        |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |polygone_precise|
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |square          |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |subplace        |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |subplace_precise|
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |transect        |
|NAT_OBJ_GEO    |In             |Inventoriel|Inventoriel  |transect_precise|
|NAT_OBJ_GEO    |St             |Stationnel |Stationnel   |precise         |


# Existence d'un floutage sur la données (champ : `id_nomenclature_blurring`, nomemclature `Existence d'un floutage sur la donnée`)
- `non` par défaut