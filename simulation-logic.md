Slide 1: Title Slide
Visual: Zeiss Logo (Top Right), Project Name in big bold text.

Subtitle: Proof of Concept: Bayesian Reliability Modeling.

Footer: SMT DDQQ Department (Digital Design & Quality Assurance).

Slide 2: The Challenge & Objective
The Problem: Current quality gates are "Binary" (Pass/Fail). They often block safe builds (False Positives) or miss complex risks (False Negatives).

The Goal: Build a "Smart Gate" that predicts the probability of a crash before deployment.

Key Question: Can we use historical data to catch the crashes that simple rules miss?

Slide 3: Data Strategy (Synthetic Simulation)
Visual: [Paste the Mermaid Flowchart here] (The one you made in Draw.io).

Content:

Simulated a realistic CI/CD environment (1,000 Builds).

Data Sources Integrated:

Azure DevOps: Process metrics (Churn, Complexity).

Black Duck: Security posture (Vulnerabilities).

Machine Logs: The "Ground Truth" (Crash vs. Stable).

Method: Used weighted probabilistic generation to mimic non-linear risks (e.g., High Churn + Low Testing = High Risk).

Slide 4: Phase 1: The Baseline (Rule-Based Model)
Visual: A simple text box or graphic showing: IF (Crit_Vuln > 0) THEN Block.

The Logic: Applied standard industry thresholds (e.g., Code Churn > 200 lines).

The Result:

Accuracy: ~78%

The Failure: It missed "Silent Killers"—builds with passing metrics that still crashed due to complex interactions.

Takeaway: Deterministic rules are necessary but insufficient.

Slide 5: Phase 2: The Solution (Bayesian Network)
Visual: [Create a simple box diagram: Churn + Security + Tests -> Crash] (Or use a screenshot of the code output showing the DAG structure).

Why Bayesian?

Handles Uncertainty (Does not need perfect data).

Learns Conditional Dependencies (e.g., "Medium Vulnerabilities are only dangerous if Churn is High").

Performance:

Accuracy: ~80% (Improved detection of edge cases).

Key Win: Correctly identified "Scenario C" (High Churn but Safe Security) as Low Risk, preventing unnecessary delays.

Slide 6: Phase 3: Stress Testing (Monte Carlo)
Visual: [Paste the Green Bell Curve Graph here] (The one you generated in Jupyter).

What this shows:

We didn't just predict a number; we predicted a Risk Distribution.

Insight: For a borderline build, the Mean Risk is 3.4%, but the simulation shows a "Tail Risk" of up to 12%.

Business Value: Gives managers a "Confidence Level" rather than just a Yes/No.

Slide 7: Phase 4: The Prototype Dashboard
Visual: [Paste a Screenshot of your Streamlit App here].

Features:

Real-time Risk Calculation.

Interactive "What-If" Analysis for Developers.

Automated Decision Logging.

Status: Functional Prototype ready for demo.

Slide 8: Conclusion & Next Steps
Summary: We successfully proved that a Probabilistic Model outperforms simple Rules for assessing release risk.

Roadmap (Next 4 Weeks):

Connect: Replace CSVs with live Zeiss API data.

Refine: Tune the probabilities with real D100 incident history.

Deploy: Host the Streamlit dashboard on the internal Zeiss server.


{
  "LeanIXApplications": [
    {
      "LeanIxApplicationId": "4ddd3242-3d08-4205-a5ab-3f9acb7a2060",
      "Repositories": [
        {
          "Id": "4d94b793-a824-4ed4-b41b-1a1e51e12868",
          "DefaultBranch": "refs/heads/develop",
          "IsDisabled": false,
          "IsFork": true,
          "Name": "MiDaS.ERIS.API",
          "Size": 25913211,
          "Url": "https://dev.azure.com/ZEISSgroup-SMT/6f689bc1-dd62-43f8-9096-b6785e83b213/_apis/git/repositories/4d94b793-a824-4ed4-b41b-1a1e51e12868",
          "AmountOfCommits": 5957,
          "Branches": [
            {
              "Name": "refs/heads/develop",
              "Url": "https://dev.azure.com/ZEISSgroup-SMT/6f689bc1-dd62-43f8-9096-b6785e83b213/_apis/git/repositories/4d94b793-a824-4ed4-b41b-1a1e51e12868/refs?filter=heads%2Fdevelop",
              "Commits": [
                {
                  "Id": "9ae129fc28abda8c38d971eb50ed0c4cfb9846b0",
                  "ChangeCountAdd": 0,
                  "ChangeCountEdit": 2,
                  "ChangeCountDelete": 0,
                  "ChangeCountTotal": 2,
                  "CommitDate": "2026-01-27T05:48:53Z",
                  "RelatedWorkItems": [
                    {
                      "Id": "1629589",
                      "Title": null,
                      "Status": null,
                      "WorkItemType": null,
                      "AreaPath": null,
                      "IterationPath": null,
                      "Url": "https://dev.azure.com/ZEISSgroup-SMT/_apis/wit/workItems/1629589"
                    }
                  ],
                  "Url": "https://dev.azure.com/ZEISSgroup-SMT/6f689bc1-dd62-43f8-9096-b6785e83b213/_apis/git/repositories/4d94b793-a824-4ed4-b41b-1a1e51e12868/commits/9ae129fc28abda8c38d971eb50ed0c4cfb9846b0"
                },
                {
                  "Id": "022e56a26c31b2ff8f81547463bfce826a051a1f",
                  "ChangeCountAdd": 11,
                  "ChangeCountEdit": 5,
                  "ChangeCountDelete": 0,
                  "ChangeCountTotal": 16,
                  "CommitDate": "2025-12-23T14:07:22Z",
                  "RelatedWorkItems": [
                    {
                      "Id": "1617082",
                      "Title": null,
                      "Status": null,
                      "WorkItemType": null,
                      "AreaPath": null,
                      "IterationPath": null,
                      "Url": "https://dev.azure.com/ZEISSgroup-SMT/_apis/wit/workItems/1617082"
                    }
                  ],
                  "Url": "https://dev.azure.com/ZEISSgroup-SMT/6f689bc1-dd62-43f8-9096-b6785e83b213/_apis/git/repositories/4d94b793-a824-4ed4-b41b-1a1e51e12868/commits/022e56a26c31b2ff8f81547463bfce826a051a1f"
                },
                {
                  "Id": "b841fdb63e0379193fb6237efcfb358c09d1b348",
                  "ChangeCountAdd": 4,
                  "ChangeCountEdit": 3,
                  "ChangeCountDelete": 0,
                  "ChangeCountTotal": 7,
                  "CommitDate": "2025-12-19T05:48:41Z",
                  "RelatedWorkItems": [
                    {
                      "Id": "1640040",
                      "Title": null,
                      "Status": null,
                      "WorkItemType": null,
                      "AreaPath": null,
                      "IterationPath": null,
                      "Url": "https://dev.azure.com/ZEISSgroup-SMT/_apis/wit/workItems/1640040"
                    }
                  ],
                  "Url": "https://dev.azure.com/ZEISSgroup-SMT/6f689bc1-dd62-43f8-9096-b6785e83b213/_apis/git/repositories/4d94b793-a824-4ed4-b41b-1a1e51e12868/commits/b841fdb63e0379193fb6237efcfb358c09d1b348"
                },
                {
                  "Id": "b4985965a527640a14549110511a987abf67ef20",
                  "ChangeCountAdd": 0,
                  "ChangeCountEdit": 7,
                  "ChangeCountDelete": 0,
                  "ChangeCountTotal": 7,
                  "CommitDate": "2025-12-17T14:22:01Z",
                  "RelatedWorkItems": [
                    {
                      "Id": "1609723",
                      "Title": null,
                      "Status": null,
                      "WorkItemType": null,
                      "AreaPath": null,
                      "IterationPath": null,
                      "Url": "https://dev.azure.com/ZEISSgroup-SMT/_apis/wit/workItems/1609723"
                    },