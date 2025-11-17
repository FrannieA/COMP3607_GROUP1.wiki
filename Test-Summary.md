# Test Summary
|Test # | Test Name | Purpose | Expected Outcome | Status |
|---|---|---|---|---|
| 1 | testPlayerAddScore | Verify that adding score updates the player's total | Score increases with correct amount | Passed |
| 2 | testPlayerGetName | Verify player name is stored/returned correctly | Return's Alice | Passed |
| 3 | testCorrectLetterAnswer | Ensure answer checking works for correct letter | Returns true | Passed |
| 4 | testIncorrectLetterAnswer | Ensure incorrect answer is rejected | Returns false | Passed |
| 5 | testNumberAnswer | Ensure numeric option input matches correct letter | Returns true | Passed |
| 6 | testSetAnswered | Validate that a question can be marked answered | Returns true | Passed |
| 7 | testAddAndRetrieveQuestions | Ensure questions are stored and retrieved by category | Category list contains question | Passed |
| 8 | testGetCategories | Confirm categories are detected uniquely | Category count=2 | Passed |
| 9 | testLoggerCreatesCSVLog | Ensure Logger writes a gameplay CSV on event | game_event_log.csv exists & has data | Passed |
| 10 | testTXTReportWriter | Ensure TXT report writer writes a file | test_report.txt exists | Passed |
| 11 | testPDFReportWriter | Ensure PDF report writer writes a file | test_report.pdf exists | Passed |
| 12 | testDOCXReportWriter | Ensure DOCX report writer writes a file | test_report.docx exists | Passed |
| 13 | testFactoryProduceCorrectStrategies | Verify strategy factory returns correct writer types | TXT/PDF/DOCX strategies created correctly | Passed |
| 14 | testFactoryDefaultstoCSV | Unknown type defaults to CSV writer | Returns CSVWriteStrategy | Passed |
| 15 | testCSVReader | Test if CSV Reader loads correctly | Category has 5 questions | Passed |
| 16 | testJSONReader | Test if JSON Reader loads correctly | Category has 5 questions | Passed |
| 17 | testXMLReader | Test if XML Reader loads correctly | Category has 5 questions | Passed |