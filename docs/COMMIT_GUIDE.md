# Commit guide (for the team)

1. One member creates a private repository on GitHub and adds the others as collaborators.
2. Each member:
       git clone <repo-url>
       git config user.name  "Her Name"
       git config user.email "her-university-email"
3. Add your own files, then:
       git add <files>
       git commit -m "D3: add R4 timetable test cases"
       git push
4. Before submission, export the repository: download it as ZIP from GitHub, or run
       git bundle create IS1476_repo.bundle --all
   and save the output of `git log --stat > git_log.txt` next to it.
