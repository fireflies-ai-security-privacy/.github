Fireflies AI is safe enough for many business meetings, but its security badges and its day-to-day privacy defaults are two different things. It has SOC 2 Type II certification, ISO/IEC 42001 certification, AES-256 encryption at rest, and a clear policy against training generative AI models on your meeting content. The harder questions are its visible recording bot, default sharing settings, US data processing, and lawsuits alleging that its speaker recognition creates biometric voiceprints.

For a typical team, Business is the sensible starting point if you need unlimited storage and controlled external sharing. It costs **$19 per seat per month billed yearly**, or $228 upfront for each seat. Pro is enough for individual users and internal meetings, while Enterprise is mainly for organizations with HIPAA, retention, SSO, or data-storage requirements.

> **Quick recommendation:** Choose Pro if you only need searchable notes and can restrict sharing yourself. Choose Business if you regularly share recaps outside the company or need unlimited storage. Before paying, [👉 review Fireflies’ current plans and security-related features](https://fireflies.ai/?fpr=li83) and confirm the settings your workspace actually needs.

<img width="3091" height="1773" alt="image" src="https://github.com/user-attachments/assets/57c602ad-f6c2-4d1d-a47d-932393dc136e" />

## Fireflies plans, prices, and purchase links

Prices below are in US dollars and were cross-checked against figures published in December 2026. Pro and Business have a large gap between monthly and annual billing. Annual prices require payment for the full year upfront. There is no verified public promo code included here, so treat checkout as the final word on your total, including any applicable taxes.

| Plan | Core configuration and important limits | Price | Billing period | Purchase |
| --- | --- | --- | --- | --- |
| Free | 400 minutes of storage for the whole team; 20 AI credits; useful for testing. Transcript downloads are documented on Pro and higher plans. | $0 | Free | [ Try Fireflies Free](https://fireflies.ai/pricing?fpr=li83) |
| Pro | 8,000 minutes of storage per seat; video recording, downloads, AI Skills and voice agents. Recent plan reviews list a two-hour recording cap. Meeting privacy and recap-audience controls apply. | $10 per seat/month annually, or $18 monthly | $120 per seat upfront annually, or monthly billing | [ Choose Fireflies Pro](https://fireflies.ai/pricing?fpr=li83) |
| Business | Unlimited storage, video recording, team analytics and conversation intelligence. Supports password-protected external sharing with link expiration. Admins can manage retention and permissions through Groups. | $19 per seat/month annually, or $29 monthly | $228 per seat upfront annually, or monthly billing | [ Choose Fireflies Business](https://fireflies.ai/pricing?fpr=li83) |
| Enterprise | Custom data retention, Private Storage, Rules Engine and Super Admin. Pricing lists SSO and SCIM. HIPAA-ready only with Private Storage and a signed BAA. | $39 per seat/month, annual only | $468 per seat upfront | [ Review Fireflies Enterprise](https://fireflies.ai/pricing?fpr=li83) |

Annual billing saves $96 per Pro seat compared with twelve monthly payments of $18. Business saves $120 per seat annually compared with twelve payments of $29. Those are real savings only if you are confident you will use the service for the year.

Subscriptions renew automatically at the then-current fee unless cancelled at least 24 hours before the current period ends. Cancellation takes effect at the end of the paid period, and unused credits expire with it. I could not confirm a general money-back guarantee, so do not assume annual plans can be refunded if you change your mind. Cancelling a paid plan moves the account to Free and leaves existing meetings available within Free limits. It does not delete your recordings.

## Does Fireflies train AI on your meetings?

Fireflies says it does not use your meeting data to train AI models. The commitment applies on every plan, including Free. Its privacy policy states that it does not use personal information for AI model training, and its terms say it will not use User Content to train, retrain or fine-tune generative AI models.

Its AI vendors are also contractually barred from training on your data. Fireflies describes a Zero Data Retention arrangement for core meeting processing: vendors do not keep meeting audio, video, transcripts or summaries after processing, do not access the material once the job is finished, and do not use it for training. Named subprocessors include transcription providers such as AssemblyAI and Soniox and AI providers including OpenAI and Anthropic. Check the current subprocessor list if your organization restricts particular vendors.

Zero Data Retention needs one qualification. It applies to vendor processing. Fireflies still keeps the recording, transcript and recap in your workspace. Your data does not disappear after a summary is generated.

There are also two places where the simple “no training” summary becomes incomplete:

- Fireflies’ data processing agreement, section 2.6, permits deidentified data to be created to improve Fireflies products and services and for other business purposes. It commits not to re-identify that data except where permitted by law. That clause is separate from the promise not to train generative models on User Content.
- Data sent through MCP to tools such as ChatGPT or Claude is processed under those tools’ terms. Fireflies says it cannot guarantee deletion, retention or training rules once the transcript leaves its platform. Slack, CRM and other integrations similarly follow the destination service’s policies.

You remain the data owner, and Fireflies describes itself as a data custodian. Its internal teams do not have access to meeting content by default. Access for purposes such as support requires your explicit permission. You can also delete a meeting yourself, with one restriction: only the meeting owner can delete it.

## Encryption and compliance: what the labels actually mean

Fireflies uses AES-256 encryption for stored data and TLS 1.2 or higher for data in transit. That covers transcripts, recordings and other account data, including stored metadata such as calendar events and emails. Some Fireflies pages call this “end-to-end encryption,” but it should not be confused with **client-side end-to-end encryption** using keys held only by you. Fireflies still processes your recordings and produces transcripts and summaries.

Its documented security and compliance position is:

- SOC 2 Type II, with an independent annual audit. Fireflies says the report is provided after signing a mutual NDA.
- ISO/IEC 42001 certification for responsible AI governance. Fireflies does not claim ISO 27001.
- GDPR compliance controls and a data processing agreement. Your own lawful use of the product still depends on your configuration and, where required, a Data Protection Impact Assessment.
- Participation in the EU-US Data Privacy Framework, with the listing showing original certification on May 9, 2024.
- HIPAA-ready service on Enterprise with Private Storage and a signed Business Associate Agreement. The badge alone does not create HIPAA compliance. A BAA can be requested through Fireflies’ security contact.
- FERPA support through a Data Sharing Agreement, with Private Storage available on Enterprise for data locality.

If healthcare data is involved, budget for Enterprise rather than assuming Pro or Business can be made HIPAA-ready through settings. The three conditions travel together: Enterprise, Private Storage and a signed BAA.

[👉 Check Fireflies’ published security controls](https://fireflies.ai/security?fpr=li83) before sending it a regulated meeting. For procurement, also request the SOC 2 report and review the current subprocessor list rather than relying on badges alone.

## The privacy defaults are the part most buyers miss

Fireflies gives you useful privacy controls, but several defaults are broader than a cautious team would choose. These settings matter more to daily confidentiality than the encryption label.

| Setting | Default described in Fireflies documentation | What to change |
| --- | --- | --- |
| Meeting visibility | **Teammates & anyone with link** | Use Only participants, Only teammates, or Only me. Under the default, teammates can open a meeting in All Meetings even if they did not attend. |
| Recap email recipients | **Everyone on the invite** | Choose only yourself and your Fireflies team, or only yourself. The default covers internal and external calendar invitees. |
| Auto-join | By default, the notetaker joins meetings with a web conferencing link on your calendar | Limit it to meetings you own, meetings with teammates, or only meetings where you invite `fred@fireflies.ai`. |
| Pre-meeting recording notice email | Off by default | Turn it on if your process requires advance notice. Fireflies documents an email about an hour before the meeting with a way to decline. |
| Auto-delete | Off, and custom retention is an Enterprise feature | Set retention deliberately. Enterprise auto-delete applies to future meetings, so enable it before sensitive calls rather than after archiving them. |

You can change visibility in the Meeting Notepad. Options include limiting a meeting to participants, making it private, or sharing it by link. Business and Enterprise users can share externally with a password-protected link and set an expiration period.

Enterprise has one more access rule that administrators should understand. A Super Admin can bypass meeting privacy restrictions, including a meeting marked Only me. Fireflies says this role requires legal documentation and its approval, but it still belongs in your internal access policy. Do not assume “Only me” excludes a properly authorized workspace Super Admin.

## Bot visibility, consent, and the voiceprint lawsuits

The Fireflies notetaker joins as a visible participant with a readable display name. It also posts a message in the meeting chat with a link to Fireflies’ privacy policy. That makes recording noticeable, but visibility is not the same as consent.

Fireflies’ own consent guidance says that a visible bot plus a chat message may not satisfy applicable consent laws. Its terms put responsibility on the person sharing someone else’s speech to obtain participant permission. If auto-join is enabled, the bot can join even when you are not present, provided you invited it and the platform allows guest bots. A waiting room can stop it from entering until someone admits it, depending on the platform’s settings.

Turning on the pre-meeting notice email adds another safeguard. Fireflies says that when this option is enabled and a participant declines, the notetaker will not join. You should still decide which notice and consent standard applies to each call rather than treating one tool setting as a universal legal answer.

In the European Union, recording generally needs a lawful basis under GDPR Article 6, commonly consent or legitimate interest. Telling people about the recording is a separate transparency obligation under Articles 13 and 14. If audio is processed to identify individuals, Article 9 biometric-data rules can come into play, generally requiring explicit consent. Cross-border calls create another complication because participants in different places can trigger different recording laws.

The voiceprint issue is also the subject of active litigation. In *Fricker v. Fireflies.AI Corp.*, case number 1:26-cv-02675 in the Northern District of Illinois, plaintiffs allege under the Illinois Biometric Information Privacy Act that Speaker Recognition creates voiceprints, potentially including for people who never created a Fireflies account. The allegations are claims, not court findings.

Fireflies and Martinez-related claims were consolidated in June 2026, with a consolidated complaint filed June 24. Fireflies moved to dismiss on July 15. Briefing was completed on August 26, discovery was stayed, and the most recent docket check reflected in my sources, dated December 7, still showed no ruling. A separate California case, *Parrinello v. Fireflies.AI Corp.*, had been on hold while the Illinois case proceeded, according to an October docket check.

There is also a discrepancy worth knowing about. Fireflies’ trust center says no voiceprints are created, while its privacy policy says providers may generate Voice Data that could count as biometric data under Illinois law. If biometric data is a concern for your organization, do not resolve that conflict by assumption. Ask Fireflies in writing how speaker recognition and Voice Data processing work for your workspace, and have counsel review the answer.

An earlier Illinois case, *Cruz v. Fireflies.AI Corp.*, was voluntarily dismissed by the plaintiff on March 11, 2026. It should not be counted as another active case.

## Where Fireflies stores data, and how long it keeps it

By default, meeting data is stored and processed on US cloud infrastructure using AWS and Google Cloud. Enterprise Private Storage changes where new meeting data is stored. Fireflies-managed Private Storage uses a dedicated environment, with Google Cloud US West in Los Angeles documented as its location. Enterprise customers can also arrange Bring Your Own Storage on AWS S3 or Google Cloud Storage with Fireflies’ customer team.

EU storage does not necessarily mean EU-only processing. Fireflies’ storage guidance says, “Your data will be stored in the EU, but processed in the US.” That distinction matters for EU teams assessing cross-border transfers.

US data residency questions also extend beyond geography. As a US company, Fireflies can fall within the US CLOUD Act, which can reach records within a provider’s possession, custody or control even when those records are outside the United States. GDPR Article 48 separately addresses recognition of third-country court orders. Putting a storage bucket in Europe does not, by itself, remove that legal issue. Teams with a strict prohibition on sending meeting speech to a US vendor need an architectural solution, not just an EU storage option.

There is no default deletion date for meetings. Fireflies’ privacy policy says account-related personal information is kept for as long as the account remains active. Free, Pro and higher-plan storage figures are capacity limits, not automatic expiry periods.

You have three different deletion actions, and they do different things:

- **Delete one meeting:** Only the owner can do it. Fireflies says the meeting is permanently removed and cannot be recovered.
- **Delete your account:** Go to Settings, then Account, then Delete my account. The account is deactivated immediately and permanently deleted after 30 days. Support can recover it during that window. Fireflies’ privacy policy also describes personal information being deleted within 30 days of account closure.
- **Cancel a subscription:** This changes the account to Free. Existing meetings remain subject to Free limits and are not erased.

If someone else recorded you, Fireflies’ privacy policy directs you to ask the meeting host to delete it. If a bot keeps appearing after you leave a workspace, the cause can be a colleague’s account or a cancelled subscription that never deleted the underlying account.

Before closing an account, you can request a full export. It includes recordings, transcripts, summaries, attendee details and metadata, delivered as an archive with a download link valid for seven days. Individual transcript and recording downloads are documented on Pro and higher plans. Exporting first is sensible because the workspace, rather than your laptop, is the canonical storage location while you use Fireflies.

## Which plan is safest for your situation?

**Choose Pro for personal or small internal teams.** Its $120 annual upfront cost is easier to justify when you mainly need transcripts, summaries, downloads and searchable meeting history. Pro can be configured with private meetings and restricted recap emails. Paying for Business does not fix consent problems or move your data out of US processing.

**Choose Business for most teams that share notes externally.** Its annual price is $228 per seat, and it adds unlimited storage, team analytics, conversation intelligence and password-protected external links with expiration. The unlimited-storage difference is practical: Pro’s 8,000 minutes per seat is finite, while Business does not put that storage cap on your archive. Business still lacks Enterprise-only custom retention, Private Storage and Rules Engine controls.

[👉 Compare Pro and Business on Fireflies’ pricing page](https://fireflies.ai/pricing?fpr=li83) with your monthly recording volume and sharing requirements in mind. Annual billing is the cheaper commitment, but only after you have tested Free or a monthly plan and tightened the defaults.

**Choose Enterprise only when a specific requirement forces it.** Custom data retention, Private Storage, Rules Engine, Super Admin, SSO and SCIM are legitimate reasons. HIPAA requires the Enterprise package with Private Storage and a signed BAA. At $468 per seat upfront each year, buying Enterprise merely to avoid changing meeting visibility settings is poor value.

## Who should not use Fireflies?

Skip it, or test a bot-free approach first, if your meetings cannot have an additional participant joining and recording, or if your consent process depends on people not noticing an invitation. Also pause if your policy forbids sending meeting speech to a US vendor. EU Private Storage does not eliminate US processing.

It is a weak fit for highly confidential conversations where the standard link-sharing default would be unacceptable unless an administrator locks settings down first. It also does not suit buyers who need automatic transcript deletion without Enterprise, client-held encryption keys, or a confirmed general refund guarantee on annual plans.

My final choice is Pro at $120 per seat for a year for internal, non-regulated notes, and Business at $228 per seat for teams that need unlimited storage and controlled external sharing. Pay Enterprise’s $468 per seat only for a named compliance or administration requirement. Before your first sensitive call, turn off broad auto-join, restrict recap recipients and meeting visibility, enable recording notices where appropriate, and verify those settings with a test meeting. You can start that test through [👉 Fireflies’ official signup page](https://fireflies.ai/?fpr=li83).
