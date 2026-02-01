Abhi


graph TD
    Start((Start: Define 1000 Builds))
    
    subgraph "Step 1: Azure DevOps"
        GenChurn[Generate Code Churn]
        LogicChurn{Weighted Randomness}
        Small[Small Fix: 80%]
        Big[Big Refactor: 20%]
        CalcComp[Calculate Complexity]
        CalcTest[Calculate Test Pass Rate]
    end

    subgraph "Step 2: Security Scan"
        GenVuln[Generate Vulnerabilities]
        LogicVuln{Probabilistic Choice}
        Safe[Safe: 85%]
        Risky[Risky: 15%]
    end

    subgraph "Step 3: Hidden Logic"
        CalcRisk[Calculate Risk Score]
        MathRisk[Risk = Churn + Vulns + TestFails]
        DiceRoll{Roll the Dice}
    end

    subgraph "Step 4: Outcome"
        Crash[CRASH: Incident Logged]
        NoCrash[SUCCESS: 0 Downtime]
        Merge[MERGE DATASETS]
        Master[(Final CSV)]
    end

    Start --> GenChurn
    GenChurn --> LogicChurn
    LogicChurn --> Small
    LogicChurn --> Big
    Small --> CalcComp
    Big --> CalcComp
    CalcComp --> CalcTest
    
    Start --> GenVuln
    GenVuln --> LogicVuln
    LogicVuln --> Safe
    LogicVuln --> Risky
    
    CalcTest --> CalcRisk
    Safe --> CalcRisk
    Risky --> CalcRisk
    
    CalcRisk --> MathRisk
    MathRisk --> DiceRoll
    
    DiceRoll --> Crash
    DiceRoll --> NoCrash
    
    Crash --> Merge
    NoCrash --> Merge
    Merge --> Master