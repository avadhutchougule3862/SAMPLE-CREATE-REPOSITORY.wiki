Step 1: Clone Repository
git clone https://github.com/<username>/data-science-project.git
cd data-science-project
Step 2: Check Existing Branches
git branch
Step 3: Create First Feature Branch
git checkout -b feature-data-analysis
Step 4: Create and Commit Project File
echo "Data Analysis Feature" > analysis.py
git add .
git commit -m "Added data analysis feature"
Step 5: Create Second Feature Branch
git checkout main
git checkout -b feature-visualization
Step 6: Add Changes to Second Branch
echo "Data Visualization Feature" > visualization.py
git add .
git commit -m "Added data visualization feature"
Step 7: View All Branches
git branch
Step 8: Merge First Feature Branch
git checkout main
git merge feature-data-analysis
Step 9: Merge Second Feature Branch
git merge feature-visualization
Step 10: Create Merge Conflict
Modify the same line in README.md in different branches.
Then merge both branches to generate a conflict.
Step 11: Resolve the Conflict
Open README.md.
Select the required content manually.
Remove conflict markers and save the file.
Step 12: Add Resolved File
git add README.md
Step 13: Commit Conflict Resolution
git commit -m "Resolved merge conflict"
Step 14: Push Merged Project to GitHub
git push origin main
Step 15: Verify Branches on GitHub
Open the GitHub repository and check the Branches section.
Verify: main, feature-data-analysis, feature-visualization