## Discord CI-meldingen via Webhooks

In dit project worden Discord webhooks gebruikt om automatisch meldingen te sturen wanneer een GitHub Actions CI-workflow slaagt of faalt. Zodra er een commit wordt gepusht, start de CI-pipeline en stuurt GitHub Actions bij afronding een bericht naar een Discord-serverkanaal.

Het Discord-bericht bevat informatie over de repository, de gebruikte branch, de bijbehorende commit en een link naar de GitHub Actions run. Hierdoor is direct zichtbaar waar een fout is ontstaan en kan snel actie worden ondernomen.

Webhooks werken uitsluitend in Discord-serverkanalen en niet in groepschats of DM’s. De webhook-URL is gevoelig en moet daarom geheim worden gehouden.

<img width="553" height="583" alt="image" src="https://github.com/user-attachments/assets/eb02ba9a-26f5-4571-ab7e-71ee2e8d1fee" />
