---
title: Konfigurieren und starten
description: Konfigurieren Sie die mobilen Kanäle in Adobe Journey Optimizer (AJO) und Adobe Experience Platform (AEP), integrieren Sie sie mit mobilen Apps und stellen Sie sicher, dass sie für die Ausführung von Marketing-Kampagnen bereit sind.
feature: Overview
role: Developer, Admin
level: Beginner, Intermediate
hide: false
index: true
jira: KT-19869
last-substantial-update: 2025-12-18T00:00:00.000Z
exl-id: d8ffe406-b54b-455f-bd41-7d1fef0a4714
product_v2:
  - id: cb954087-f4fc-4456-afb9-e939cabcdc79
    internal-label: Journey Optimizer
feature_v2:
  - id: bb359667-ec7d-4d4b-8663-5850fc219d32
    internal-label: Administration
subfeature_v2:
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: dc29219ecc60b914f89ab5f7f8a67b67dfcd491a
workflow-type: tm+mt
source-wordcount: '3810'
ht-degree: 36%
---

# Konfigurieren und starten

Für **Administratoren** und **Entwickler von Mobile Apps** wird in diesem Abschnitt gezeigt, wie Sie in Adobe Journey Optimizer Mobile- und Web-Kanäle konfigurieren und starten. Es behandelt Voraussetzungen, Berechtigungen und Platform-Unterstützung und führt Sie dann durch die Erstellung App-spezifischer Konfigurationen.

>[!IMPORTANT]
>
> Wenn Sie neu bei Journey Optimizer und Experience Platform sind, machen Sie sich mit den grundlegenden Datenverwaltungskonzepten in Journey Optimizer vertraut, indem Sie diesen Kurs absolvieren: [Daten für die intelligente Journey-Aktivierung in Adobe Journey Optimizer entwickeln](https://experienceleague.adobe.com/de/courses/ajo-engineer-data-for-intelligent-journey-activation){target="_blank"}
>

## Mobile-Funktionen in Adobe Journey Optimizer

Erfahren Sie, welche mobilen Funktionen Adobe Journey Optimizer für Entwickler, Marketing-Experten und Produkt-Teams bietet, einschließlich Push-Messaging, In-App-Messaging und Personalisierung von Inhalten.

>[!VIDEO](https://video.tv.adobe.com/v/3409520?captions=ger&quality=12&learn=on){transcript=true}


## Kanalkonfiguration

### Mobile Push und In-App

Mobile-Implementierungen in Journey Optimizer beginnen mit der Integration von **Adobe Experience Platform Mobile SDK** in Ihre App. SDKs sind für die Datenerfassung und die Interaktion mit Adobe Experience Platform (AEP) und seinen Anwendungen wie Adobe Journey Optimizer (AJO) von entscheidender Bedeutung.

#### Was ist die Mobile SDK:

Die mobile SDK:

* Sammelt App-Ereignisse (Bildschirmansichten, Tippen, Käufe, Lebenszyklus-Ereignisse usw.) und sendet sie an die **Adobe Experience Platform Edge Network**.
* Verwaltet **Identität** und **Einverständnis**, damit Journey Optimizer Kundenprofile sicher erstellen und verwenden kann.
* Registriert und aktualisiert **Push-Token** und sendet **Push- und In-App-Tracking-Ereignisse** zurück an Adobe Experience Platform.
* Integriert mit der **[Journey Optimizer Mobile-Erweiterung](https://developer.adobe.com/client-sdks/edge/adobe-journey-optimizer)**, damit Nachrichten End-to-End bereitgestellt, gerendert und gemessen werden können.

Ohne die in Ihrer App integrierte Mobile SDK kann Journey Optimizer nicht zuverlässig:

* Versand und Tracking von Mobile-Push- und In-App-Nachrichten.
* Rendern und Verfolgen von Inhaltskarten.
* Verwenden Sie das In-App-Verhalten in Echtzeit, um Journey in Triggern zu erstellen und Erlebnisse zu personalisieren.

#### Geführte Kanaleinrichtung für neue Implementierungen

Für neue mobile In-App- und Push-Implementierungen ist die Einrichtung geführter Kanäle der empfohlene Ausgangspunkt. Dies reduziert das Risiko falsch konfigurierter Datenströme oder fehlender Erweiterungen und führt Sie durch die SDK-Validierung mit Assurance.

>[!PREREQUISITES]
>
>Vergewissern Sie sich, dass Sie Folgendes haben:
>
> * **Adobe Journey Optimizer** (AJO) für Ihre Organisation bereitgestellt.
> * Zugriff auf Adobe Experience Platform mit [Datenerfassungs- und Journey Optimizer-Berechtigungen](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/configuration/guided-setup/set-mobile-config#:~:text=Required%20permissions).
> * Administratorrechte in AJO für Kanal- und Konfigurationseinstellungen.
> * Zugriff auf den Quellcode Ihrer Mobile App (iOS, Android oder plattformübergreifendes Framework).
> * Für Ihre App sind die erforderlichen Funktionen auf Betriebssystemebene aktiviert (z. B. Push-Berechtigungen, Erweiterungen des Benachrichtigungs-Service, Hintergrundmodi).
> * Wenn Sie die vorhandene Konfigurationsoption verwenden, stellen Sie sicher, dass Sie die [aktuellen Adobe Experience Platform Mobile SDK-Versionen](https://developer.adobe.com/client-sdks/home/current-sdk-versions/){target="_blank"} verwenden


>[!VIDEO](https://video.tv.adobe.com/v/3449631/?captions=ger&learn=on)

Weitere Informationen finden Sie unter [Erste Schritte mit der Einrichtung geführter Kanäle](https://experienceleague.adobe.com/docs/journey-optimizer/using/configuration/guided-setup/set-mobile-config.html?lang=de){target="_blank"}


#### Manuelle Konfiguration des Push-Kanals

Die folgenden Handbücher führen Sie durch alles, was Sie für die effektive manuelle Konfiguration und Verwendung von Push-Benachrichtigungen benötigen, vom Verständnis des Datenflusses und der Integration mit Services wie Firebase und Apple Push Notification Service (APNs) bis zum Einrichten von Mobile Apps und Testbenachrichtigungen.

<!--
CARDS
* https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs
{title = Push notification data flow and components}
{description = Learn how to setup and understand key services and workflows involved with push notifications in Journey Optimizer.}
{image = https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/media_1f6e99fa57e318230d92f5dde619c450690b5d27a.png?width=2000&format=webply&optimize=medium}
{target = _blank}

* https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-configuration
{image = https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/media_1134ddf9b0f7d39bb365d4884a1d603fd4aa5bbdf.png?width=2000&format=webply&optimize=small}
{target = _blank}
* https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/overview 
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Push notification data flow and components">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs" title="Datenfluss und Komponenten von Push-Benachrichtigungen" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/media_1f6e99fa57e318230d92f5dde619c450690b5d27a.png?width=400&format=webply&optimize=medium" alt="Datenfluss und Komponenten von Push-Benachrichtigungen"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs" target="_blank" rel="referrer" title="Datenfluss und Komponenten von Push-Benachrichtigungen">Datenfluss und Komponenten von Push-Benachrichtigungen</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie wichtige Services und Workflows einrichten und verstehen, die mit Push-Benachrichtigungen in Journey Optimizer verbunden sind.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Push notification configuration">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-configuration" title="Konfiguration von Push-Benachrichtigungen" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/media_1134ddf9b0f7d39bb365d4884a1d603fd4aa5bbdf.png?width=400&format=webply&optimize=small" alt="Konfiguration von Push-Benachrichtigungen"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        Konfiguration von <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-configuration" target="_blank" rel="referrer" title="Konfiguration von Push-Benachrichtigungen">Push-Benachrichtigungen</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie Ihre Umgebung für das Senden von Push-Benachrichtigungen mit Journey Optimizer konfigurieren</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-configuration" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Implement Adobe Experience Cloud in mobile apps tutorial">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/overview" title="Tutorial zur Implementierung von Adobe Experience Cloud in Mobile Apps" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/overview./media_1c75750ec1be623e56a379ca69ef6c495799e52a5.png?width=400&format=png&optimize=medium" alt="Tutorial zur Implementierung von Adobe Experience Cloud in Mobile Apps"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/overview" target="_blank" rel="referrer" title="Tutorial zur Implementierung von Adobe Experience Cloud in Mobile Apps">Tutorial zur Implementierung von Adobe Experience Cloud in Mobile Apps</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie die Mobile Apps von Adobe Experience Cloud implementieren. Dieses Tutorial führt Sie durch eine Implementierung von Experience Cloud-Programmen in einer Swift- oder Android-Beispielanwendung.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/overview" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

#### Zusätzliche Ressourcen


<!--
CARDS
* https://developer.adobe.com/client-sdks/home/getting-started/get-the-sdk
{target = _blank}
* https://developer.adobe.com/client-sdks/home/base/assurance
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Get the Adobe Experience Platform Mobile SDK">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://developer.adobe.com/client-sdks/home/getting-started/get-the-sdk" title="Abrufen der Adobe Experience Platform Mobile SDK" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://developer.adobe.com/shared/images/adobe-social-share.png" alt="Abrufen der Adobe Experience Platform Mobile SDK"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://developer.adobe.com/client-sdks/home/getting-started/get-the-sdk" target="_blank" rel="referrer" title="Abrufen der Adobe Experience Platform Mobile SDK">Adobe Experience Platform Mobile SDK abrufen</a>
                    </p>
                    <p class="is-size-6">Ein Handbuch, in dem erläutert wird, wie Sie Adobe Experience Platform Mobile SDK in Ihrer Anwendung installieren.</p>
                </div>
                <a href="https://developer.adobe.com/client-sdks/home/getting-started/get-the-sdk" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Adobe Experience Platform Assurance overview">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://developer.adobe.com/client-sdks/home/base/assurance" title="Übersicht über Adobe Experience Platform Assurance" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://developer.adobe.com/shared/images/adobe-social-share.png" alt="Übersicht über Adobe Experience Platform Assurance"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://developer.adobe.com/client-sdks/home/base/assurance" target="_blank" rel="referrer" title="Übersicht über Adobe Experience Platform Assurance">Übersicht über Adobe Experience Platform Assurance</a>
                    </p>
                    <p class="is-size-6">Eine Übersicht über die Adobe Experience Platform Assurance Mobile-Erweiterung.</p>
                </div>
                <a href="https://developer.adobe.com/client-sdks/home/base/assurance" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

#### Checkliste für die Eignung für Mobile SDK

Bevor Sie die App an Marketing-Fachleute übergeben, bestätigen Sie in **[Assurance](https://developer.adobe.com/client-sdks/home/base/assurance/){target="_blank"}**, dass:

>[!SUCCESS]
> 
> [ ] Core SDK + Journey Optimizer-Erweiterungen werden geladen,\
> [ ] Ereignisse fließen im richtigen Datenstrom und in den richtigen Datensätzen,\
> [ ]Identität und Einverständnis sind bei allen wichtigen Ereignissen vorhanden,\
> [ ] Push-Token und Interaktionen werden verfolgt und\
> [ ] Mindestens eine Test-In-App-Nachricht oder -Inhaltskarte wurde angezeigt und als Impression aufgezeichnet.


### Inhaltskarten

<!--
CARDS
* https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/content-card-lp
{title = Configure content cards support in Mobile SDK}
{description = Learn how to integrate content cards in your mobile application using Messaging SDK.}
{image = https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/media_17623afb1c5e280b7fb6861b4003d0ef8f8bea24d.jpg?width=2000&format=webply&optimize=medium}
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Configure content cards support in Mobile SDK">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/content-card-lp" title="Konfigurieren der Unterstützung für Inhaltskarten im Mobile SDK" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/media_17623afb1c5e280b7fb6861b4003d0ef8f8bea24d.jpg?width=400&format=webply&optimize=medium" alt="Konfigurieren der Unterstützung für Inhaltskarten im Mobile SDK"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/content-card-lp" target="_blank" rel="referrer" title="Konfigurieren der Unterstützung für Inhaltskarten im Mobile SDK">Konfigurieren der Unterstützung für Inhaltskarten in Mobile SDK</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie mit Messaging SDK Inhaltskarten in Ihre Mobile App integrieren.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/content-card-lp" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

### Live-Aktivitäten

Live-Aktivitäten liefern dauerhafte Aktualisierungen in Echtzeit auf dem iOS-Sperrbildschirm/in Dynamic Island und im Benachrichtigungsschatten von Android im Verlauf einer Aktivität (z. B. eine Bestellung oder ein Versand auf dem Transportweg).

>[!PREREQUISITES]
>
>**iOS**
>
> * iOS 16.1+ für grundlegende Live-Aktivitäten, iOS 17.2+ für Push-to-Start-Unterstützung und iOS 18+ für Broadcast-Kanal-Unterstützung.
> * Xcode 14.0+ und Swift 5.7+.
> * AEP Mobile SDK: iOS Messaging 5.11.0 oder höher sowie die Erweiterung **AEPMessagingLiveActivity** und das **ActivityKit** von Apple.

So konfigurieren Sie die Mobile SDK für Live-Aktivitäten:

1. Importieren Sie die Frameworks **AEPMMessaging**, **AEPMessagingLiveActivity** und **ActivityKit** in Ihr iOS-Projekt.
2. Definieren Sie die Attribute Ihrer Aktivität in einer Struktur, die `LiveActivityAttributes` entspricht, mit einer `liveActivityData`-Eigenschaft (`liveActivityID` für einzelne Benutzer oder `channelID` für Sendungen) und einer `ContentState`-Struktur für den dynamischen Inhalt, der im Laufe der Zeit aktualisiert wird.
3. Rufen Sie `Messaging.registerLiveActivity()` in Ihrem AppDelegate nach der Initialisierung von SDK auf, um die Token-Erfassung und Lebenszyklusverwaltung zu aktivieren.
4. Implementieren Sie eine `ActivityConfiguration`, um die Widget-Benutzeroberfläche für den Sperrbildschirm und die dynamische Insel zu definieren.
5. Optional können Sie Trigger-Aktivitäten lokal vom Code Ihrer App aus starten, aktualisieren und sie remote von Journey Optimizer aus senden.
6. Implementieren Sie optional `LiveActivityAssuranceDebuggable`, um Live-Aktivitäten in Adobe Assurance zu debuggen.

Die vollständige Konfigurationsreferenz, einschließlich Android-Setup, finden Sie unter [Konfigurieren der Live-Aktivität](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/live-activity/configure-live-activity/mobile-live-configuration-sdk){target="_blank"}.

### WhatsApp

Erfahren Sie, wie Sie den **WhatsApp-Kanal** konfigurieren:

<!--
CARDS
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/whatsapp-channel/set-up-whatsapp-channel
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Set up the WhatsApp channel">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/whatsapp-channel/set-up-whatsapp-channel" title="Einrichten des WhatsApp-Kanals" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3470277/?captions=ger&format=jpeg&nocache=1765310599408" alt="Einrichten des WhatsApp-Kanals"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/whatsapp-channel/set-up-whatsapp-channel" target="_blank" rel="referrer" title="Einrichten des WhatsApp-Kanals">Einrichten des WhatsApp-Kanals</a>
                    </p>
                    <p class="is-size-6">Dieses Tutorial führt Sie durch die Einrichtung des WhatsApp-Kanals in Adobe Journey Optimizer, um Echtzeit-Messaging für geschäftliche Zwecke zu ermöglichen.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/whatsapp-channel/set-up-whatsapp-channel" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

### SMS/MMS/RCS

Konfigurieren Sie **SMS-/MMS-/RCS-Kanäle** mit den Standardanbietern (Twilio, Sinch oder Infobip) oder verwenden Sie einen benutzerdefinierten SMS-Anbieter:

<!--
CARDS
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-sms-channel
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-custom-sms-provider
{description = Learn how to configure custom SMS providers in Journey Optimizer, set up API credentials and webhooks, manage opt-in/opt-out keywords, and launch personalized campaigns.}
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-mms-api-credentials-and-channel-surfaces
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-rcs
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Configure SMS API credentials and channel surfaces">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-sms-channel" title="Konfigurieren von SMS-API-Anmeldedaten und Kanaloberflächen" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3413355?format=jpeg&nocache=1765310599850" alt="Konfigurieren von SMS-API-Anmeldedaten und Kanaloberflächen"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-sms-channel" target="_blank" rel="referrer" title="Konfigurieren von SMS-API-Anmeldedaten und Kanaloberflächen">Konfigurieren von SMS-API-Anmeldeinformationen und Kanaloberflächen</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie Journey Optimizer mit einem SMS-Dienstleister verbinden und wie Sie eine SMS-Kanaloberfläche erstellen.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-sms-channel" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Configure a custom SMS provider">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-custom-sms-provider" title="Konfigurieren eines benutzerdefinierten SMS-Anbieters" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3431625/?format=jpeg&nocache=1765310599834" alt="Konfigurieren eines benutzerdefinierten SMS-Anbieters"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-custom-sms-provider" target="_blank" rel="referrer" title="Konfigurieren eines benutzerdefinierten SMS-Anbieters">Konfigurieren eines benutzerdefinierten SMS-Anbieters</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie benutzerdefinierte SMS-Anbieter in Journey Optimizer konfigurieren, API-Anmeldeinformationen und Webhooks einrichten, Opt-in-/Opt-out-Schlüsselwörter verwalten und personalisierte Kampagnen starten.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-custom-sms-provider" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Configure MMS API credentials and channel surfaces">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-mms-api-credentials-and-channel-surfaces" title="Konfigurieren von MMS-API-Anmeldedaten und Kanaloberflächen" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3438055/?captions=ger&format=jpeg&nocache=1765310599863" alt="Konfigurieren von MMS-API-Anmeldedaten und Kanaloberflächen"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-mms-api-credentials-and-channel-surfaces" target="_blank" rel="referrer" title="Konfigurieren von MMS-API-Anmeldedaten und Kanaloberflächen">Konfigurieren von SMS-API-Anmeldedaten und Kanaloberflächen</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie Journey Optimizer mit einem MMS-Dienstanbieter verbinden und wie Sie eine MMS-Kanaloberfläche erstellen.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/configure-mms-api-credentials-and-channel-surfaces" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Set up RCS in Journey Optimizer">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-rcs" title="Einrichten von RCS in Journey Optimizer" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3464764/?captions=ger&format=jpeg&nocache=1765310600192" alt="Einrichten von RCS in Journey Optimizer"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-rcs" target="_blank" rel="referrer" title="Einrichten von RCS in Journey Optimizer">Einrichten von RCS in Journey Optimizer</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie an Ihre Marke angepasste, interaktive RCS-Nachrichten in Adobe Journey Optimizer mithilfe eines benutzerdefinierten SMS-Anbieters konfigurieren und senden. Dieses Tutorial führt Sie durch die Einrichtung von API-Anmeldedaten, Webhooks und Kanalkonfigurationen sowie anschließend durch die Erstellung einer Journey für umfassende, personalisierte Messaging-Erlebnisse – und all dies innerhalb der nativen Messaging-App.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/configuration/channel-configuration/sms-mms-channel/set-up-rcs" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

## Einhaltung von Datenschutzgesetzen und Platform-Richtlinien.

<!--
CARDS
* https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent
* https://experienceleague.adobe.com/de/docs/journey-optimizer/using/privacy/privacy-landing-page{image=../mobile-learning-hub/assets/privacy.webp}{title = Privacy Features in Adobe Journey Optimizer}{description = Learn how to process privacy requests, audit user actions, manage consent, apply governance rules, and leverage advanced security options like Customer Managed Keys.}
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/data-governance-framework
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/classify-data-using-lables
{cta = Watch}
{target = _blank}
* https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/create-data-usage-policies
{target = _blank}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Implement consent for Platform Mobile SDK implementations">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent" title="Implementieren des Einverständnisses für Implementierungen von Platform Mobile SDK" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent./media_12356d2400b5ad641e8356a6883441b38a129c968.png?width=400&format=png&optimize=medium" alt="Implementieren des Einverständnisses für Implementierungen von Platform Mobile SDK"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent" target="_blank" rel="referrer" title="Implementieren des Einverständnisses für Implementierungen von Platform Mobile SDK">Einverständnis für Implementierungen von Platform Mobile SDK implementieren</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie das Einverständnis in einer Mobile App implementieren.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Privacy Features in Adobe Journey Optimizer">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/privacy/privacy-landing-page" title="Datenschutzfunktionen in Adobe Journey Optimizer" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="../mobile-learning-hub/assets/privacy.webp" alt="Datenschutzfunktionen in Adobe Journey Optimizer"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/privacy/privacy-landing-page" target="_blank" rel="referrer" title="Datenschutzfunktionen in Adobe Journey Optimizer">Datenschutzfunktionen in Adobe Journey Optimizer</a>
                    </p>
                    <p class="is-size-6">Erfahren Sie, wie Sie Datenschutzanfragen verarbeiten, Benutzeraktionen prüfen, Einverständnis verwalten, Governance-Regeln anwenden und erweiterte Sicherheitsoptionen wie kundenseitig verwaltete Schlüssel nutzen können.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer/using/privacy/privacy-landing-page" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Weitere Informationen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Data Governance Framework Overview">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/data-governance-framework" title="Übersicht über das Data-Governance-Framework" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/33153/?captions=ger&format=jpeg&nocache=1765310600883" alt="Übersicht über das Data-Governance-Framework"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/data-governance-framework" target="_blank" rel="referrer" title="Übersicht über das Data-Governance-Framework">Übersicht über das Data Governance-Framework</a>
                    </p>
                    <p class="is-size-6">Machen Sie sich mit den Governance-Funktionen in Adobe Experience Platform vertraut.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/data-governance-framework" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Classify data using labels">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/classify-data-using-lables" title="Klassifizieren von Daten mithilfe von Labels" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3422789?captions=ger&format=jpeg&nocache=1765310600887" alt="Klassifizieren von Daten mithilfe von Labels"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/classify-data-using-lables" target="_blank" rel="referrer" title="Klassifizieren von Daten mithilfe von Labels">Klassifizieren von Daten mithilfe von Labels</a>
                    </p>
                    <p class="is-size-6">Informationen darüber, wie sich Schemata und Datensätze mit Labels versehen lassen.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/classify-data-using-lables" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Create Data Usage Policies">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/create-data-usage-policies" title="Erstellen von Richtlinien zur Datennutzung" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/37126/?captions=ger&format=jpeg&nocache=1765310600676" alt="Erstellen von Richtlinien zur Datennutzung"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/create-data-usage-policies" target="_blank" rel="referrer" title="Erstellen von Richtlinien zur Datennutzung">Erstellen von Richtlinien zur Datennutzung</a>
                    </p>
                    <p class="is-size-6">Informationen darüber, wie sich Richtlinien zur Datennutzung erstellen und verwalten lassen.</p>
                </div>
                <a href="https://experienceleague.adobe.com/de/docs/journey-optimizer-learn/tutorials/data-governance-and-privacy/create-data-usage-policies" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">Ansehen</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->


## Häufige Implementierungsfehler und wie diese vermieden werden

Die meisten Probleme mit Mobilgeräten haben ihren Ursprung in der **SDK- oder Datenerfassungskonfiguration**, nicht in den Journey Optimizer-Journey oder -Kampagnen selbst. Verwenden Sie die nachstehende Tabelle, um die Fehlerursache zu ermitteln, und erweitern Sie dann den entsprechenden Abschnitt, um weitere Details anzuzeigen.

### Fallstricke auf einen Blick

| # | Problem/Symptom | Häufig auftretende Fehler | Fehlerbehebung auf einen Blick |
|---|----------------------------------------------|-----------------------------------------------------|------------------------------------------|
| 1 | Einrichtung des geführten Kanals schlägt fehl; kein oder geringer Traffic | [SDK-Versionen oder -Erweiterungen nicht abgestimmt](#1-sdk-versions-and-extensions-not-aligned-with-channel-requirements) | Aktualisieren von SDK-/Erweiterungsversionen; in Assurance validieren |
| 2 | Tracking von Batches schlägt fehl; Fehler in AEP | [Datenströme oder Datensätze falsch konfiguriert](#2-misconfigured-datastreams-or-datasets) | Zuordnen von Ereignissen zu Ereignis-Datensätzen und Profilen zu Profil-Datensätzen |
| 3 | Journey feuern nicht; seltsame Personalisierung | [Identität oder Einverständnis fehlt/ist inkonsistent](#3-missing-or-inconsistent-identity-and-consent) | Implementieren von Edge Identity &amp; Consent; Überprüfen in Assurance |
| 4 | Kein Push-Versand oder Öffnungen in Berichten | [Registrierung oder Tracking von Push-Token fehlerhaft](#4-push-token-registration-and-tracking-not-wired-correctly) | Fehlerbehebung bei Token-Registrierung und Interaktions-Tracking über SDK |
| 5 | Keine In-App-Impressions trotz aktiver Kampagnen | [In-App-Nachrichten oder -Inhaltskarten werden nicht angezeigt](#5-in-app-messages-or-content-cards-not-displaying) | Überprüfen von Messaging-Erweiterungen, Triggern und Assurance-Entscheidungsantworten |

### Detaillierte Anleitungen pro Fallstrick

Öffnen Sie die Fallgrube, die Ihren Symptomen entspricht, um zu sehen, was überprüft werden muss und wie es behoben werden kann.

+++ &#x200B;1. SDK-Versionen und -Erweiterungen, die nicht den Kanalanforderungen entsprechen
**Was Sie bemerken werden**

* Push- oder In-App-Aktivitäten erreichen das Gerät nicht.
* Einrichtung des geführten Kanals oder Kanalvalidierung schlägt fehl.
* In Assurance fehlen Erweiterungen für Journey Optimizer, Edge oder Identity.

**Zu überprüfende Elemente**

* Verwenden Sie die für die Einrichtung geführter Kanäle erforderlichen Erweiterungsversionen **Mobile Core** und **Journey Optimizer**?
* In **Assurance**, unter „Erweiterungen und Ereignisse“:
  * Werden die erwarteten Erweiterungen geladen?
  * Werden Ereignisse an die Edge Network gesendet und quittiert?

**Fehlerbehebung**

* Führen Sie ein Upgrade auf die unterstützten Erweiterungsversionen für Mobile SDK und Journey Optimizer durch.
* Erstellen Sie die App neu, stellen Sie erneut eine Verbindung mit Assurance her und führen Sie die Einrichtung des geführten Kanals erneut aus.

Siehe: [Einrichten von Mobile und Web](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/configuration/guided-setup/set-mobile-config){target="_blank"}

+++

+++ &#x200B;2. Falsch konfigurierte Datenströme oder Datensätze
**Was Sie bemerken werden**

* Ereignisse oder Push-Tracking-Batches schlagen in Platform-Datensätzen fehl.
* Fehler bei der Datenaufnahme (z. B. „Aktualisierungen werden für Ereignisse nicht unterstützt„).
* Push- oder In-App-Berichte zeigen wenig oder kein Tracking.

**Zu überprüfende Elemente**

* Hat jemand **Systemschemata oder Datensätze** geändert, die für das Journey Optimizer-Tracking erstellt wurden?
* In Ihrem **Datenstrom**:
  * Sind Erlebnisereignisse einem **Ereignisdatensatz** zugeordnet?
  * Sind Profilattribute einem **Profildatensatz** zugeordnet?

**Fehlerbehebung**

* Bearbeiten Sie keine von AJO erstellten Systemdatensätze/-schemata.
* Korrigieren Sie die Datenstromzuordnung (Ereignisse → Ereignisdatensatz, Profile → Profildatensatz).
* Bevorzugt die Einrichtung geführter Kanäle oder die dokumentierten Schritte des Datenstroms anstelle von Ad-hoc-Änderungen.

Siehe: [Fluss von Push-Benachrichtigungen in Adobe Journey Optimizer](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs){target="_blank"}

+++

+++ &#x200B;3. Fehlende oder inkonsistente Identität und Einverständnis
**Was Sie bemerken werden**

* Journey nehmen für App-Benutzer nicht den erwarteten Trigger vor.
* Personalization stimmt nicht mit dem Verhalten der Benutzenden in anderen Kanälen überein.
* Ereignisse werden in Experience Platform angezeigt, Profile sehen jedoch fragmentiert aus.

**Zu überprüfende Elemente**

* Ist **Identität für Edge Network** implementiert und sendet eine stabile primäre ID (z. B. Anmelde-ID)?
* Wird das **Einverständnis für Edge Network** implementiert und aktualisiert, wenn sich die Voreinstellungen ändern?
* In **Assurance**:
  * Enthalten ausgehende Ereignisse Einverständniswerte?
  * Enthalten diese IDs konsistent ECID und Ihre primären IDs?

**Fehlerbehebung**

* **Identität für Edge Network** in der App implementieren oder korrigieren.
* Implementieren Sie das **Einverständnis für Edge Network** und verbinden Sie es mit der Einverständnis-Benutzeroberfläche Ihrer App.
* Testen Sie in Assurance erneut, bis Identität und Einverständnis bei allen relevanten Ereignissen angezeigt werden.

Siehe: [Implementieren des Einverständnisses für Implementierungen von Platform Mobile SDK](https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/app-implementation/consent){target="_blank"}

+++

+++ &#x200B;4. Push-Token-Registrierung und -Tracking sind nicht korrekt verkabelt.
**Was Sie bemerken werden**

* Benutzende erhalten nie Push-Benachrichtigungen, obwohl Kampagnen oder Journey ausgeführt werden.
* Push-Berichte zeigen keine Öffnungen, Abbrüche oder Interaktionen.

**Zu überprüfende Elemente**

* Registriert die App das Push-Token bei der Journey Optimizer-Erweiterung:
  * Bei der ersten Installation?
  * Nach jedem App-Update?
  * Wann immer das Betriebssystem das Token aktualisiert?
* Wird in Assurance das Tracking von Ereignissen angezeigt, wenn ein Benutzer eine Benachrichtigung öffnet oder schließt?

**Fehlerbehebung**

* Fügen Sie den Code hinzu, der:
  * Registriert das Token über die Journey Optimizer Mobile-Erweiterung, sobald es erstellt oder aktualisiert wird.
  * Sendet Push-Interaktionsereignisse (Öffnen, Schließen, benutzerdefinierte Aktionen) über die Mobile SDK.
* Verwenden Sie Assurance, um zu bestätigen, dass Registrierungs- und Tracking-Ereignisse erwartungsgemäß ausgelöst werden.

Siehe: [Fluss von Push-Benachrichtigungen in Adobe Journey Optimizer](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/push/push-config/push-gs){target="_blank"}

+++

+++ &#x200B;5. In-App-Nachrichten oder Inhaltskarten werden nicht angezeigt
**Was Sie bemerken werden**

* In-App-Nachrichten oder -Inhaltskarten werden trotz aktiver Kampagnen oder Journey nie angezeigt.
* Berichte zeigen 0 Impressionen an.

**Zu überprüfende Elemente**

* Sind die Erweiterungen **Journey Optimizer Mobile Messaging/In-App** und **Messaging SDK** in der App installiert und registriert?
* In Ihrer **Tags**-Konfiguration:
  * Gibt es Regeln, die Trigger für die richtigen Ereignisse (z. B. Bildschirmansichten oder benutzerspezifische Ereignisse) anfordern?
* In **Assurance**:
  * Wenn diese Ereignisse ausgelöst werden, sehen Sie, wie In-App- oder Inhaltskarten-Entscheidungsanfragen ausgelöst werden?
  * Sehen Sie Antworten, die von der Edge Network zurückgegeben werden?

**Fehlerbehebung**

* Installieren und registrieren Sie die erforderlichen Messaging-Erweiterungen.
* Regeln hinzufügen oder korrigieren, die Entscheidungen von Triggern zu Ihren Zielereignissen (Bildschirme, benutzerdefinierte Ereignisse) ermöglichen.
* Stellen Sie bei Inhaltskarten Folgendes sicher:
  * Abrufen von Karten über die Messaging-SDK-APIs.
  * Rendern Sie sie in Ihrer Benutzeroberfläche.
  * Rückverfolgung von Interaktionen über die SDK.

Siehe:
* [Erstellen und Senden von In-App-Nachrichten](https://experienceleague.adobe.com/de/docs/platform-learn/implement-mobile-sdk/experience-cloud/journey-optimizer/journey-optimizer-inapp){target="_blank"}
* [Konfigurieren der Unterstützung für Inhaltskarten im Mobile SDK](https://experienceleague.adobe.com/de/docs/journey-optimizer/using/channels/content-card/configure/content-card-lp){target="_blank"}

+++

## Zusätzliche Ressourcen

* [Verwenden der CDN-basierten Client-seitigen Personalisierung (ODD) auf Mobilgeräten für schnellere Personalisierungen (Blog)](https://experienceleaguecommunities.adobe.com/t5/journey-optimizer-blogs/using-cdn-based-client-side-personalization-odd-on-mobile-for/ba-p/761626?profile.language=de){target="_blank"}
* [The Secret to Next-Level Mobile App Engagement and Growth (Summit Session)](https://business.adobe.com/de/summit/2025/sessions/the-secret-to-nextlevel-mobile-app-engagement-s603.html)
