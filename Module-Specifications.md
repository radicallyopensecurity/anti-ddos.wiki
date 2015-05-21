## Phase 1

#### Netflow Sensor
**Purpose:** Create netflow data from data on network interface.  
**Input:** Network packets.  
**Input Source:** Interfaces.  
**Output:** Flow data.  
**Output Destination:** Database engine / nfdump db.  
**Functions:** Filtering, Sampling.  

#### Correlation Engine (Boolean)
**Purpose:** Compare baseline traffic to current traffic.  
**Input:** Netflow data.  
**Input Source:** Database engine.  
**Output:** Statistics overview, Threat alerts.  
**Output Destination:** Reporting Engine.  
**Functions:** Data Analysis, Threat Detection.  

#### CLI
**Purpose:** Accepts user input and configurations.  
**Input:** Text-based commands.  
**Input Source:** User Input / API.  
**Output:** System information, configurations.  
**Output Destination:** Command Prompt.  
**Functions:** System configuration, user interaction.  