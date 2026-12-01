# Harness-qwen-code-abandonn-
Logs et modifications sur la base qwen code, abandon pour passer sur pi.
Données séparées entre deux dossiers, 
il y'a les résultats des benchmarks (taches choisis dans tb2.1)
et pour chaques versions (ou presque) il y'a le dossier equivalent qui donne les documents modifiés depuis la dernière version.
C'est à trier.

j'ai passé pas mal de temps sur un harness qui était basé sur une longue instruction (planner) de production d'un plan et de suit de celui avec template puis adapation à la tache,  
et modifications obligatoires à chaques changements d'étapes pour forcer une méthodologie stricte et fiable. C'est ce repo.

Vous pouvez voir cette version abandonné ici, vous pouvez lire le planner de v20.8 qui était le plus abouti dans benchmark jinja/v20/v20.8 , avec lui il y'a deux set de méthodologie pour la tache précise du benchmark (tb 2.1 write compressor) précis que j'essayais de réussir avec cette structure. 

Il y'avait aussi une gate,  la dernière est celle de v20.7.3 qui tenait sur le droit chemin le modèle avec des injections de prompts si il réflechissait trop (sans passer à l'action), qui verifait la phase du plan actuelle et qu'elles étaient toutes suvient par le modèle...

J'ai laissé la partie résultats des benchmarks aussi, pour montrer l'évolution de la qualité des logs, et théoriquement de l'amélioration des résultats. J'ai aussi mis une capture pour montrer la quantité de benchmarks (même si ça veut pas dire grand chose).
