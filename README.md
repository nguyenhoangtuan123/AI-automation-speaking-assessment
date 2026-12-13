# AI Speaking Assessment

An n8n workflow that helps English teachers collect speaking assignments and review suggested scores in Google Sheets. Students enter their ID and access code, choose an open topic for their class, and upload an audio or video recording.

The workflow transcribes each recording and suggests scores for **grammar, vocabulary, and content**. Each criterion is scored from 0 to 10 in half-point increments. Teachers review the transcript, flagged errors, and comments before sharing feedback with students.

> The rubric targets Vietnamese high school students at CEFR levels A2–B1. Scoring relies on the transcript. The workflow does not evaluate pronunciation, intonation, or video footage. Transcription errors can affect scores.

## How it works

```mermaid
flowchart TD
    A[Enter student ID and access code] --> B{Credentials match?}
    B -->|No| C[Show sign-in error]
    B -->|Yes| D[Load open topics for the class]
    D --> E[Select a topic and upload a recording]
    E --> F{Under 25 million bytes?}
    F -->|No| G[Stop processing]
    F -->|Yes| H[Convert audio to WAV with FFmpeg]
    H --> I{Peak volume above threshold?}
    H -->|Conversion error| J[Log submission as No data]
    I -->|No| J
    I -->|Yes| K[Transcribe English speech with Whisper]
    K --> L[Generate scores and feedback with GPT-OSS]
    L --> M[Save results for teacher review]
    M --> N[Delete temporary files]
    J --> N
```

- **Upload** — The form accepts one `.mp4`, `.mov`, `.m4a`, `.mp3`, or `.wav` file. The `If` node only processes files **smaller than 25,000,000 bytes**.
- **Audio processing** — FFmpeg converts the audio to mono 16 kHz, 16-bit PCM WAV. The `max_volume > -35 dB` check measures peak volume. Loud background noise can pass this check.
- **Transcription and scoring** — The workflow calls Groq’s `whisper-large-v3-turbo` for transcription and `openai/gpt-oss-120b` for topic-based assessment. Edit the rubric in the `Prompt chấm bài` node.

## Run locally

You’ll need Git, Docker with Docker Compose, a [Groq API key](https://console.groq.com/keys), and a Google service account with edit access to your spreadsheet.

### 1. Start n8n

```sh
git clone https://github.com/nguyenhoangtuan123/AI-automation-speaking-assessment.git
cd AI-automation-speaking-assessment
docker volume create n8n_local_data
docker compose up -d --build
docker compose ps
```

Open [localhost:5678](http://localhost:5678) and create an owner account on first launch.

The [Dockerfile](Dockerfile) packages n8n `2.49.7` with FFmpeg and FFprobe from `mwader/static-ffmpeg:6.0`. The [Compose configuration](docker-compose.yml) sets the time zone to `Asia/Ho_Chi_Minh` and mounts two storage locations.

| Host storage | Container path | Purpose |
| --- | --- | --- |
| Docker volume `n8n_local_data` | `/home/node/.n8n` | Persists n8n data when the container is recreated |
| Local directory `./files` | `/home/node/.n8n-files` | Holds uploaded files and converted WAV files during processing |

Compose declares the volume as external, so create it before the first launch. If a volume with that name already exists, Docker reuses its contents. Before starting a second instance, check whether the container name `n8n` or port `5678` is already in use.

### 2. Set up Google Sheets

Create a spreadsheet with the following three tabs. Put the column headers in row 1. **Keep the Vietnamese names, accents, and spaces exactly as shown.** The workflow uses these values to look up students, filter topics, and write results.

| Tab | Column headers | Purpose |
| --- | --- | --- |
| `Học sinh` | Mã HS, Họ và tên, Lớp, Mã bí mật | Student records |
| `Chủ đề` | Lớp, Tên chủ đề, Trạng thái | Topics available to each class |
| `Submissions` | Họ và tên, Lớp, Chủ đề, Tên file, Transcript, Ngữ pháp, Từ vựng, Nội dung, Lỗi sai, Nhận xét, Trạng thái | Submissions and assessment results |

Add one sample student to `Học sinh`.

| Mã HS | Họ và tên | Lớp | Mã bí mật |
| --- | --- | --- | --- |
| HS001 | Demo Student | 10A1 | demo-001 |

Add a matching topic to `Chủ đề`.

| Lớp | Tên chủ đề | Trạng thái |
| --- | --- | --- |
| 10A1 | Describe your favorite hobby | Mở |

Format student IDs and access codes as plain text to preserve leading zeros. Assign each student a unique ID. The topic dropdown only includes rows where the class matches and the status is `Mở` (open).

### 3. Import the workflow and connect services

In n8n, create a workflow, select **⋯ → Import from File**, and open [SrfX7legxN9EkbQq.json](workflows/SrfX7legxN9EkbQq.json). The workflow appears as **AI speaking assessment**. The separate [webhook workflow](workflows/lw6eRgDicSPMsAz4.json) is optional and runs independently of the submission form.

| Service | Credential setup | Nodes |
| --- | --- | --- |
| Google Sheets | Enable the Google Sheets API, create a Google Service Account credential in n8n, and share the spreadsheet with the service account email as an **Editor**. | `tìm học sinh`, `Lấy chủ đề`, `Append row in sheet`, `ghi bài không có tiếng` |
| Groq | Create a **Header Auth** credential. Set **Name** to `Authorization` and **Value** to `Bearer <GROQ_API_KEY>`. Replace the entire placeholder, including brackets, with your key. | `HTTP Request`, `Chấm LLM` |

Reselect **Document** and **Sheet** in all four Google Sheets nodes. Point `tìm học sinh` to `Học sinh` and `Lấy chủ đề` to `Chủ đề`. Point both write nodes to `Submissions`. Verify the column mappings after switching spreadsheets.

### 4. Correct field references before testing

In [commit 6403451](https://github.com/nguyenhoangtuan123/AI-automation-speaking-assessment/commit/64034516dacd8ed4a7f14a85b63c0803ae076052), the first form collects only the student ID and password. Several expressions still look there for the student’s name, class, topic, and filename. In both Google Sheets write nodes, switch the following fields to **Expression** mode and use these values.

| Column | Expression |
| --- | --- |
| Họ và tên | `{{ $('tìm học sinh').first().json['Họ và tên'] }}` |
| Lớp | `{{ $('tìm học sinh').first().json['Lớp'] }}` |
| Chủ đề | `{{ $('Trang nộp bài').first().json['Chủ đề bài nói'] }}` |
| Tên file | `{{ $('Trang nộp bài').first().json.Recording[0].filename }}` |

In `Prompt chấm bài`, replace the expression after `Topic:` with the **Chủ đề** expression above. Leave the transcript section unchanged. If you use the `Tên học sinh` field in `Transcript`, set it to the **Họ và tên** expression.

## Test a submission

1. Select **Execute Workflow** and open the test form from `On form submission`.
2. Enter `HS001` and `demo-001`. Check that the greeting shows the sample student’s name, then select **Describe your favorite hobby**.
3. Upload a clear 15–30 second recording in English.
4. Open **Executions** and inspect the run. In `Submissions`, verify the student’s name, class, topic, filename, transcript, three scores, and `Chờ duyệt` (pending review) status.
5. Repeat with a silent recording. If the peak volume stays below the threshold, the new row should show `Không có dữ liệu` (no data).

> **Known issue** — The form displays its receipt message in parallel with the size check. Students can see a confirmation even when an oversized file stops at `Edit Fields1` without creating a row. Before classroom use, move the confirmation to the successful branch of the size check and add a separate message for oversized files.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| n8n won’t open | Run `docker compose ps` and `docker compose logs --tail 100 n8n`. Check port 5678. |
| No topics appear | Compare the `Lớp` values in both source tabs and verify the status is `Mở`. If the workflow stops when the query returns zero rows, enable **Always Output Data** in `Lấy chủ đề` so the empty-state branch can run. |
| WAV conversion fails | Run `docker compose exec n8n ffmpeg -version`. Check write access to `./files` and confirm that the video contains an audio track. |
| Groq returns HTTP 401 | Check the credential in both HTTP nodes, the API key, and the space after `Bearer`. |
| Scores appear without a student name or topic | Review the expressions in step 4 and inspect the outputs of `tìm học sinh` and `Trang nộp bài`. |

## Student data and deployment

- Use synthetic data for testing. The workflow compares access codes directly against spreadsheet values. Use dedicated codes and restrict access to the spreadsheet.
- Groq receives the audio and transcript. Explain how recordings are processed before collecting student work, and limit access to results.
- Both result branches delete temporary files after writing to Sheets. If a run fails midway, check `./files` and the n8n execution history for retained data. Keep recordings, API keys, and service account keys out of Git.
- The Compose configuration enables `Execute Command`. Restrict workflow editing to trusted users. For classroom access, deploy over HTTPS, publish the workflow, and share the form’s **Production URL**. A `localhost` link only works on the machine running n8n.

