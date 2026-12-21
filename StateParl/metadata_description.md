# 1. Description of the Available Metadata

|  **Field name**                    | **Description**  |
|------|-------------|
| session_id | Internal unique ID for each session |
| speech_id | Internal unique ID for each speech contribution within the agenda |
| speaker_id | Unique speaker ID. Corresponds with the speaker ID from the original StateParl dataset |
| party_id | Internal unique ID for each party |
| legislativeperiod | The legislative period |
| sessionno | The session number |
|speechno|Sequential number indicating the order of the speech contribution within the session |
| date | The date of the session |
| source_file | Link to the source file |
| name | Full name of the speaker |
| role | Role of the speaker (e.g., presidency, government, member of parliament) |
| party | Party of the speaker |
| topic | Topic of the speech, derived using the ParlBERT-Topic-German model. Includes an additional topic, **“Presidency Action”**, flagging session moderation by the session president |
|state| Name of the federal state |
| text_raw | Transcript of the speech of the speaker (nested structure) |

---

# 2. Search Functionality

This section explains the functionality of the advanced search feature.

- **Subsection 2.1** lists the available search fields.  
- **Subsection 2.2** lists fields with fixed values and explains their meanings.  
  To achieve optimal search results, please use the terms provided in Subsection 2.2 when querying fields with fixed values.

## 2.1 List of the Search Fields

- name  
- party 
- state 
- text_raw  
- role  
- type  
- topic  
- legislativeperiod  
- sessionno  
- date  

## 2.2 Description of Fields with Fixed Values

### Party

| **Field name**              | **Description**  |
|-----------|-------------|
| AfD | Alternative für Deutschland |
| BBR | Bremer Bürgerliche Reformer |
| BD | Bündnis Deutschland |
| BfTh | Bürger für Thüringen |
| BIW | Bürger in Wut |
| BMV | Bürger für Mecklenburg-Vorpommern |
| BSW | Bündnis Sahra Wagenknecht |
| Bündnis 90/Die Grünen | Bündnis 90/Die Grünen |
| Bürgerallianz | Bürgerallianz Bremen/Bremerhaven |
| CDU | Christlich Demokratische Union Deutschlands |
| CSU | Christlich-Soziale Union |
| DIE LINKE | DIE LINKE |
| Die PARTEI | Die Partei für Arbeit, Rechtsstaat, Tierschutz, Elitenförderung und basisdemokratische Initiative |
| DP | Die Deutsche Partei |
| DVU | Deutsche Volksunion |
| FAMILIE | Familien-Partei Deutschlands |
| FDP | Freie Demokratische Partei |
| FDVP | Freiheitliche Deutsche Volkspartei |
| FW | Freie Wähler |
| Graue Panther | Die Grauen – Graue Panther |
| L.F.M. | Gruppe Löhmann, Felgenträger, Magnitz |
| LKR | Liberal-Konservative Reformer |
| M.R.F. | Gruppe Magnitz, Runge, Felgenträger |
| non-party | Speaker without party affiliation |
| NPD | Nationaldemokratische Partei Deutschlands |
| ÖDP | Ökologisch-Demokratische Partei |
| PDS | Partei des Demokratischen Sozialismus |
| Piraten | Piratenpartei Deutschland |
| Regenbogen | Regenbogen – Für eine neue Linke |
| REP | Die Republikaner |
| Schill-Partei | Partei Rechtsstaatlicher Offensive |
| SPD | Sozialdemokratische Partei Deutschlands |
| SSW | Südschleswigscher Wählerverband |

### Role

|  **Field name**                    | **Description**  |
|-----------|-------------|
| presidium | President of the session |
| mp | Member of the parliament |
| government | Member of the government |
| other | Miscellaneous |


### Type

|  **Field name**                    | **Description**  |
|-----------|-------------|
| speech | Part of a speech contribution |
| call to order | Call to order |
| interjection | Interjection |

### Topic

| **Field name**|
|-----------|
| Agriculture |
| Public |
| Domestic |
| Culture |
| Defense |
| Labor |
| Civil |
| Macroeconomics |
| Technology |
| Law |
| International |
| Government |
| Foreign |
| Transportation |
| Environment |
| Immigration |
| Social |
| Energy |
| Health |
| Housing |
| Education |
| Presidency Action |

### Date

- **Format:** `yyyy-mm-dd`

---

# 3. Fields Available in the Downloaded Data

Selected datasets can be downloaded freely in **JSON** format.

- **Subsection 3.1** provides a list of the available metadata fields.
- **Subsection 3.2** provides a description of the nested field `text_raw` 

## 3.1	List of the available metadata fields

- session_id 
- speech_id 
- speaker_id 
- party_id 
- legislativeperiod 
- sessionno 
- date 
- source_file
- speechno
- name 
- role 
- party 
- topic
- state 
- text_raw 

## 3.2 `text_raw` Field Description

The `text_raw` field contains the transcript of a single speaker’s speech contribution and has a nested structure.  
Each speech contribution is divided into individual sentences. Each sentence is represented as a single element along with its type and any available annotations.

### `text_raw` Fields

|  **Field name**                    | **Description** |
|------|-------------|
| text | Sentence of a speech contribution |
| type | See Section 2.1 |
| ner | Output of German NER in Flair + additional label **Party** (nested structure) |
| legal_ner | Output of NER for German legal text in Flair + additional label **Party** (nested structure) |
|page|	Page number in the original parliamentary transcript|
|protocol_position|Position of the sentence within the parliamentary transcript|
|seq_no|	Sequential number indicating the order of the sentence|

### `ner` and `legal_ner` Fields

|  **Field name**                    | **Description**  |
|-----------|-------------|
| label | Named entity description |
| text | Named entity text |
| start_pos | Start position of the named entity in the text |
| end_pos | End position of the named entity in the text |
