# 来源

这个项目的思路、名字和结构来自 [grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure) 和它的[英文版](https://github.com/grapeot/context-infrastructure-en)，原项目采用 MIT 许可。我们为自己的学员用自己的话重写了原则和技能，重新写了工具，并加了一个练习案例。原作者的个人经历没有放进来。感谢原作者。下面的表格列出每一部分的来历。

参考的版本：`context-infrastructure` 74511fbd，`context-infrastructure-en` 0771f286，2026 年 12 月。

## 原则

| 原项目 | 我们的 |
|---|---|
| A01 | 1. 要成品，不只要答案 |
| A02 | 2. AI 放大的是你已有的 |
| A03 | 3. 从自己做，转到带着做 |
| A04 | 4. 结果可靠，靠的是流程 |
| A05 | 11. 文件就是记忆 |
| A06 | 12. 每个工具都带着一套想法 |
| A07 | 13. 先计划，还是边做边找路 |
| A08 | 5. 写得清楚，做得才清楚 |
| A09 | 6. 动手改工具 |
| A10 | 7. 了解你，胜过更聪明 |
| A11 | 14. 工具连起来更有力 |
| A12 | 15. 做出来的东西，AI 也要能用 |
| A13 | 8. 新技术会改变工作本身 |
| M01 | 38. 小步循环，胜过完美计划 |
| M02 | 39. 卡住时，别再猜 |
| M03 | 22. 找出最要紧的那几件 |
| M04 | 9. 要管理，不只是打开就用 |
| M05 | 23. 用最简单、能一直用的办法 |
| M06 | 41. 把不同地方的想法连起来 |
| M07 | 42. 手上留不止一条线 |
| M08 | 21. 给自己搭一套系统 |
| M09 | 10. 看结果，不看忙不忙 |
| M10 | 43. 学的人停下，多半因为阻碍 |
| M11 | 44. 别让读者费力 |
| T01 | 16. 先修地基，再修零件 |
| T02 | 35. 先定什么算对，再检查 |
| T03 | 17. 分开做，是为了看得清 |
| T04 | 24. 能量就量 |
| T05 | 18. 理解能留下，代码可以重写 |
| T06 | 19. 看清谁要等谁 |
| T07 | 36. 收集、试做、检查，再放出去 |
| T08 | 20. 从问题出发，再借方法 |
| T09 | 25. 好数据本身就是第一个产品 |
| V01 | 30. 责任始终在你 |
| V02 | 31. 让错误容易被看见 |
| V03 | 32. 把背后的工作说出来 |
| V04 | 33. 会变的事实，要带日期 |
| V05 | 34. 问清楚：信任谁，信到什么程度 |
| X01 | 26. 变大会带来新问题 |
| X02 | 40. 一次只改一处 |
| X03 | 27. 最慢的一步决定速度 |
| X04 | 28. 按真实使用来选 |
| X05 | 37. 小错会一路放大 |
| X06 | 29. 先找大决定 |

## 技能

| 原项目 | 我们的 |
|---|---|
| academic_paper_conversion | `convert-files.md` |
| ai_debugging_diagnosis | `fix-a-problem.md` |
| ai_product_design | `design-an-ai-feature.md` |
| ai_programming_mindset | `build-a-small-tool.md` |
| ai_session_search_archive, tools/semantic_search | `find-past-chats.md` |
| api_key_management_1password_cli | `keep-keys-safe.md` |
| delayed_execution | `schedule-a-task.md` |
| deployment_github_actions_koyeb | `put-it-online.md` |
| external_prose, external_prose_lint, workflow_external_writing | `write-for-public.md`, `check-facts.md` |
| google_docs, share_report | `share-a-page.md` |
| growth_analytics, typefully_metrics | `read-the-stats.md` |
| gui_automation, playwright_ajax_capture | `use-a-website.md` |
| internal_visuals, workflow_internal_writing | `write-for-team.md` |
| interview_evaluation | `interview-review.md` |
| markdown_html_conversion, pdf_to_markdown | `convert-files.md` |
| openreview, skill_download_paper, workflow_research_paper_survey_writing | `read-a-paper.md` |
| product_decision_analysis | `study-a-decision.md` |
| project_scaffold | `start-a-project.md` |
| reddit_reader | `community-research.md` |
| reference_writing_thesis_catalog | `find-an-angle.md` |
| send_email | `email-draft.md` |
| skill_writing | `write-a-skill.md` |
| staged_approach | `safe-changes.md` |
| temporal_info_verification | `check-facts.md` |
| typefully_post | `social-post.md` |
| workflow_bilibili_whisper_transcription | `transcribe-video.md` |
| workflow_cognitive_profile_extraction | `find-my-principles.md` |
| workflow_deep_research_survey | `research.md` |
| workflow_knowledge_flywheel | `knowledge-library.md` |
| workflow_parallel_subagents, workflow_astra_coordinator | `split-big-tasks.md` |
| workflow_presentation_slides | `slides.md` |
| workflow_public_consensus_net_income_audit | `check-public-figures.md` |
| workflow_watchdog | `long-tasks.md` |

我们自己写的：`weekly-report.md`、`meeting-notes.md`。

没有收进来的：`mac_universal_clipboard`，它只用来修复苹果设备之间的一个功能。`playwright_ajax_capture` 只保留了「安全地重复操作」这个想法，不教调用网站的隐藏接口。`openreview` 的命令行程序没有保留。

## 脚本和工作区文件

| 原项目 | 我们的 |
|---|---|
| observer.py | `jobs/daily-review.md` |
| reflector.py | `jobs/weekly-rules.md`, `skills/distill-rules.md` |
| crontab_monitor.py | `run_job.py --status`, `jobs/workspace-check.md` |
| ai_news_survey.py | `jobs/news-brief.md` |
| daily_newsletter.py | `jobs/newsletter-draft.md` |
| opencode_client.py, opencode_job.py | `tools/run_job.py` |
| ga4_metrics.py, kit_metrics.py, typefully_metrics.py | `tools/stats.py`，读取导出的 CSV 文件 |
| typefully_post.py | `tools/post.py` |
| send_email_to_myself.py | `skills/email-draft.md`，只写草稿 |
| SOUL.md, COMMUNICATION.md | `BEHAVIOR.md` |
| USER.md | `USER.md` |
| AGENTS.md, WORKSPACE.md | `AGENTS.md` |
