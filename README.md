# AI Document Summarizer & Scheduler for Google Workspace

**Upload a file through a form. It gets summarized by AI, filed in Google Drive in a folder for its date, and scheduled as a Google Calendar event on that date with the summary as the description.**
Built October 2025.

A public n8n form takes an email, a target date and a `.pdf` or `.docx` file. The workflow then:

1. Uploads the file to Google Drive and moves it into a folder named after the date, creating that folder if needed.
2. Extracts the text, from a PDF or a DOCX.
3. Has an AI agent on Google Gemini summarize it in one paragraph.
4. Appends a row (timestamp, email, file, date, summary) to a Google Sheet.
5. Creates an all-day Google Calendar event on that date, with the summary as its description and the sender as a guest.
6. Emails the sender a confirmation with the file name, summary, Drive folder link and Calendar event link.

![Workflow canvas](screenshots/canvas.jpg)

## Stack

n8n · Form Trigger · AI Agent (LangChain) · Google Gemini 2.5 Flash · Google Drive · Google Sheets · Google Calendar · Gmail

## Nodes

| # | Node | Type | Role |
|---|---|---|---|
| 1 | On form submission | Form Trigger | Form with Email, Date and File (`.pdf, .docx`), all required |
| 2 | Upload file | Google Drive | Uploads the file to the `Form Upload` folder |
| 3 | Search files and folders | Google Drive | Looks for a folder named after the date inside `Form Upload` |
| 4 | If | If | Does that folder exist? |
| 5 | Create folder | Google Drive | False branch: creates the date folder |
| 6 | Move file | Google Drive | Moves the upload into the date folder |
| 7 | Download file | Google Drive | Fetches the file as binary for extraction |
| 8 | If1 | If | Is the extension `pdf`? |
| 9 | Extract from File | Extract From File | True branch: PDF text |
| 10 | DOCX to Text | `n8n-nodes-docx-converter` | False branch: DOCX text |
| 11 | AI Agent | LangChain Agent | System prompt: summarize the text briefly in one paragraph |
| 12 | Google Gemini Chat Model | Gemini | Language model for the agent (Gemini 2.5 Flash) |
| 13 | Simple Memory | Window Buffer Memory | Context window of 5 |
| 14 | Append row in sheet | Google Sheets | Logs Timestamp, Email, File, Date, Summary |
| 15 | Create an event | Google Calendar | All-day event on the date, sender invited, summary as description |
| 16 | Send a message | Gmail | HTML confirmation with Drive and Calendar links |

## Screenshots

| Form | Drive folders by date |
|---|---|
| ![Form](screenshots/form.jpg) | ![Drive](screenshots/drive-date-folders.jpg) |

| Sheet log | Calendar event |
|---|---|
| ![Sheet](screenshots/sheet-log.jpg) | ![Calendar](screenshots/calendar-event.jpg) |

![Confirmation email](screenshots/email-confirmation.jpg)

Full node-by-node documentation with every node's input and output: [docs/documentation.pdf](docs/documentation.pdf). The n8n printout of the workflow is [docs/workflow-export.pdf](docs/workflow-export.pdf).

## Setup

1. Import `workflow.json` into n8n.
2. Install the community node `n8n-nodes-docx-converter`.
3. Add credentials: Google Drive, Google Sheets, Google Calendar and Gmail (OAuth2), plus a Google Gemini API key.
4. Change the `Form Upload` folder (Upload file, Search files and folders, Create folder), the spreadsheet (Append row in sheet) and the calendar (Create an event) to your own.
5. Activate the workflow and open the form's production URL.

## Known limitations

- The file type check reads `filename.split('.')[1]`, so a name with more than one dot, like `report.v2.pdf`, goes down the DOCX branch. Checking the MIME type or the last extension would fix it.
- Simple Memory is keyed by `$workflow.id`, so every submission shares one memory window, and earlier documents can leak into a later summary. A summarizer needs no memory, or one keyed per execution.
- There is no error handling. If Gemini or a Google call fails, the run stops and the sender gets no email.

## Author

Angel Lee Sotes
