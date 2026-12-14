# Graph Report - hello-worlds  (2026-12-09)

## Corpus Check
- 59 files · ~291,797 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 16 file(s) not represented in the graph (top: (none) 15, .example 1)

## Summary
- 3036 nodes · 6079 edges · 175 communities (112 shown, 63 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 124 edges (avg confidence: 0.86)
- Token cost: 5,650 input · 2,950 output

## Community Hubs (Navigation)
- artifacts.py
- export.py
- Path
- HarborExecutor
- effort_default.py
- serve.mjs
- protocol.py
- task_mcp.py
- Artifact Export & Packaging
- Path
- materialize
- Entry
- local-model/serve.py
- ReplayAgent
- spec.py
- Any
- stack.py
- _main
- resolve_tasks
- agy-gemini/taskbridge.py
- ServeAgent
- Agent
- Checker
- Relay
- Stack
- custom-openai/serve.py
- Agent
- check.py
- hermes-opus/serve.py
- Any
- capture.py
- Any
- Any
- harness.py
- task-tools.ts
- run.py
- Any
- Any
- Any
- outcome
- local-model/taskbridge.py
- plan-verify/taskbridge.py
- minimal/serve.py
- build.py
- services
- Model
- stage_for_run
- Any
- TaskEnvironmentProvider
- TaskError
- DevTask
- agy-gemini/serve.py
- git_output
- Path
- private_env_file
- ._session
- Session
- build
- _Run
- runtime
- docker
- .compact
- .stream
- Members
- .compact
- .stream
- Any
- ._failure
- Plan-Verify Agent Architecture
- Sample Submissions Taskbridge
- MCPClient
- MCPClient
- MCPClient
- MCPClient
- MCPClient
- MCPClient
- stage
- capture
- litellm_settings
- Relay
- Session
- MCPServer
- Relay
- Relay
- MCPServer
- Relay
- Session
- Relay
- Session
- task_env/__init__.py
- base_url_problem
- Any
- Relay
- Session
- Relay
- Session
- Relay
- Session
- Report
- live
- _read_request
- Cancelled
- run_process
- Reply
- _read_request
- run_process
- Session
- _read_request
- Cancelled
- Reply
- _read_request
- _read_request
- Cancelled
- run_process
- _read_request
- Cancelled
- KitDockerEnvironment
- .run
- key_lines
- egress.py
- run_process
- ._upload
- _read_request
- _read_request
- Cancelled
- hashlib
- run_process
- tasks
- Outcome
- Any
- run_process
- bundle_excluded
- _remove_task
- sweep
- InfraError
- local-model/submission.yaml
- ._stages
- check
- .add
- .logs
- ._capture
- agy-gemini/submission.yaml
- .run_tool
- custom-openai/submission.yaml
- .run_tool
- _BadHeader
- _stage_git
- Kept
- cloudflared.yml
- Cancelled
- hermes-opus/submission.yaml
- plugin.yaml
- Cancelled
- minimal/submission.yaml
- node-protocol/submission.yaml
- pi-opus/submission.yaml
- plan-verify/submission.yaml
- Cancelled
- ._key_scan
- services
- fit_output
- positive_int
- start.sh
- install.sh
- Minimal Tool-Loop Harness
- Plan-Verify Agent Architecture

## God Nodes (most connected - your core abstractions)
1. `Relay` - 33 edges
2. `Agent` - 32 edges
3. `Agent` - 32 edges
4. `docker()` - 31 edges
5. `_main()` - 30 edges
6. `Entry` - 30 edges
7. `replay()` - 27 edges
8. `review_directory()` - 26 edges
9. `from_directory()` - 25 edges
10. `Checker` - 25 edges

## Surprising Connections (you probably didn't know these)
- `PLE Kaggle Competition Structure` --conceptually_related_to--> `Google PLE Kaggle Hackathon`  [INFERRED]
  raw/ple-bench_com.md → raw/Google - Agent Harness on Physical-Engineering's Last Exam _ Kaggle.pdf
- `PLE Benchmark Research Paper` --conceptually_related_to--> `PLE Benchmark Overview`  [INFERRED]
  raw/2610.30537v2.pdf → raw/ple-main/README.md
- `Adversarial Creator-Solver Pipeline` --conceptually_related_to--> `Dev Set Evaluation Runner`  [INFERRED]
  raw/2610.30537v2.pdf → raw/ple-main/eval/README.md
- `PLE Discipline Task Breakdown` --conceptually_related_to--> `Physical Engineering Four Domains`  [INFERRED]
  raw/ple-bench_com.md → raw/2610.30537v2.pdf
- `_run_blocked()` --indirect_call--> `_manifest()`  [INFERRED]
  raw/ple-main/kit/export.py → raw/ple-main/kit/artifacts.py

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **PLE Benchmark Methodology Triad** — raw_2610_30537v2_adversarial_creator_solver_pipeline, raw_2610_30537v2_expert_authored_tasks, raw_2610_30537v2_co_authored_tasks [EXTRACTED 0.95]
- **PLE Evaluation Protocol Architecture** — ple_main_docs_protocol_serve_protocol_v1, raw_ple_main_readme_harbor_runtime, ple_main_docs_rules_evaluation_scoring_metric [EXTRACTED 0.95]
- **PLE Sample Submission Agent Architectures** — ple_main_sample_submissions_plan_verify_readme_harness, ple_main_sample_submissions_agy_gemini_readme_harness, ple_main_sample_submissions_custom_openai_readme_harness, ple_main_sample_submissions_minimal_readme_harness [EXTRACTED 0.95]
- **PLE Benchmark Web Ecosystem** — ple_bench_com_website_portal, ple_bench_com_leaderboard, ple_bench_com_task_discipline_breakdown, ple_bench_com_academic_partners [EXTRACTED 0.95]

## Communities (175 total, 63 thin omitted)

### Community 0 - "artifacts.py"
Cohesion: 0.09
Nodes (20): attributes_files(), _byte_length(), _changed_files(), _clip(), _deleted_changed(), deleted_lines(), _deleted_paths(), find_root() (+12 more)

### Community 1 - "export.py"
Cohesion: 0.06
Nodes (33): _add_missing(), capped(), cut_message(), _dirty(), entry_lock(), export_run(), Exported, ExportError (+25 more)

### Community 2 - "Path"
Cohesion: 0.06
Nodes (32): could_not_open(), _dot_git_above(), from_directory(), add(), submodule(), git_flag(), git_mode(), git_stop() (+24 more)

### Community 3 - "HarborExecutor"
Cohesion: 0.06
Nodes (6): HarborExecutor, docker_failure(), DockerExecutor, ExecutorError, _read_both(), stop_command()

### Community 4 - "effort_default.py"
Cohesion: 0.07
Nodes (16): EffortDefault, gemini_level(), highest(), judged(), native_with_default(), no_web_access(), server_tools(), supported() (+8 more)

### Community 5 - "serve.mjs"
Cohesion: 0.07
Nodes (32): dependencies, undici@7.30.1, ws@8.22.0, name, private, type, BAD_REQUEST, CACHE_MARK (+24 more)

### Community 6 - "protocol.py"
Cohesion: 0.09
Nodes (18): answerable_id(), _b64(), check_request(), check_usage(), _clean(), error_result(), _fields(), harness_input() (+10 more)

### Community 7 - "task_mcp.py"
Cohesion: 0.11
Nodes (14): call(), clip(), edit_file(), error(), handle(), main(), read_bytes(), read_file() (+6 more)

### Community 8 - "Artifact Export & Packaging"
Cohesion: 0.06
Nodes (36): PLE Academic Collaborators, PLE Kaggle Competition Structure, PLE Official Benchmark Leaderboard, PLE Discipline Task Breakdown, PLE Official Website Portal, Dev-Set Artifacts Specification, Local Model Serving Gate, Google Sponsored Models (+28 more)

### Community 9 - "Path"
Cohesion: 0.09
Nodes (18): attempt_logs(), checkpoints(), watch(), export_artifacts(), export_regraded(), export_rows(), save(), _record_rows() (+10 more)

### Community 10 - "materialize"
Cohesion: 0.11
Nodes (9): server_verdict(), _copy(), _drain(), materialize(), printable(), _printable_messages(), read_replay(), review() (+1 more)

### Community 11 - "Entry"
Cohesion: 0.07
Nodes (16): _blocking(), _candidates(), _children(), Entry, from_git_tree(), from_ls_tree(), _group(), harness_files() (+8 more)

### Community 12 - "local-model/serve.py"
Cohesion: 0.12
Nodes (10): read(), chat_usage(), drop_thinking(), extra_fields(), marked(), merged(), response_input(), signed() (+2 more)

### Community 14 - "spec.py"
Cohesion: 0.09
Nodes (12): shell_path(), brief(), parse(), entry_dir(), EntryError, load(), parse(), _placeholders() (+4 more)

### Community 15 - "Any"
Cohesion: 0.10
Nodes (9): cut_trailer(), http_answer(), read_error(), read_result(), read_script(), result_of(), stopped_by(), timed_out() (+1 more)

### Community 16 - "stack.py"
Cohesion: 0.12
Nodes (9): entry_label(), _held_images(), hold_image(), image_id(), _outlast(), output_tail(), prune_images(), serve_image() (+1 more)

### Community 17 - "_main"
Cohesion: 0.08
Nodes (19): default_trials(), judge_or_exit(), judge_problem(), judged(), load_entry(), main(), _main(), need_judge() (+11 more)

### Community 18 - "resolve_tasks"
Cohesion: 0.10
Nodes (14): dataset_repo(), download_tasks(), _finished(), has_link(), _hub_failure(), HubUnreachable, latest_revision(), _newest_download() (+6 more)

### Community 19 - "agy-gemini/taskbridge.py"
Cohesion: 0.07
Nodes (12): Provider, write_bytes(), patch(), agent(), clip(), conversation(), marked(), recover() (+4 more)

### Community 22 - "Checker"
Cohesion: 0.15
Nodes (3): Checker, Runtime, Submission

### Community 23 - "Relay"
Cohesion: 0.11
Nodes (4): _host_port(), _no_proxy(), Relay, tell()

### Community 24 - "Stack"
Cohesion: 0.12
Nodes (5): cmd_up(), _until_stopped(), exit_note(), exit_wording(), Stack

### Community 25 - "custom-openai/serve.py"
Cohesion: 0.13
Nodes (10): read(), chat_usage(), drop_thinking(), extra_fields(), marked(), merged(), response_input(), signed() (+2 more)

### Community 27 - "check.py"
Cohesion: 0.09
Nodes (7): load_dev_set(), tolerant_output(), cmd_artifacts(), cmd_build(), cmd_check(), cmd_models(), main()

### Community 28 - "hermes-opus/serve.py"
Cohesion: 0.11
Nodes (8): Events, hermes_config(), model_provider(), reasoning_effort(), run_budget(), solve(), summary_route(), time_share()

### Community 29 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 30 - "capture.py"
Cohesion: 0.14
Nodes (9): CaptureError, _container(), _copy_out(), exit_status(), _extract(), _mode(), _one_by_one(), remove() (+1 more)

### Community 31 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 32 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 33 - "harness.py"
Cohesion: 0.09
Nodes (8): lfs_check(), relay(), configure(), in_catalog(), note(), provider(), Run, solve()

### Community 34 - "task-tools.ts"
Cohesion: 0.11
Nodes (18): dependencies, @earendil-works/pi-coding-agent@1.1.0, name, private, execLimit(), execOutput(), IMAGES, inTask() (+10 more)

### Community 35 - "run.py"
Cohesion: 0.06
Nodes (18): agent_limited(), allowlisted(), _brackets(), _built(), check_harbor(), fresh_copy(), _grader_said(), harbor_python() (+10 more)

### Community 36 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 37 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 38 - "Any"
Cohesion: 0.14
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 39 - "outcome"
Cohesion: 0.11
Nodes (11): asks_judge(), _ending(), finite(), JudgeError, outcome(), read_json(), reward_scale(), _task_data() (+3 more)

### Community 40 - "local-model/taskbridge.py"
Cohesion: 0.12
Nodes (12): _final(), Finished, lines(), run(), run_process(), pump_err(), pump_out(), serve_forever() (+4 more)

### Community 41 - "plan-verify/taskbridge.py"
Cohesion: 0.12
Nodes (12): _final(), Finished, lines(), run(), run_process(), pump_err(), pump_out(), serve_forever() (+4 more)

### Community 42 - "minimal/serve.py"
Cohesion: 0.15
Nodes (7): clip(), marked(), recover(), run_tool(), shorten(), solve(), tool()

### Community 43 - "build.py"
Cohesion: 0.11
Nodes (9): daemon_resources(), _fetch_problem(), limits(), _relative_url(), remote_daemon(), require_local_daemon(), submodule_problems(), _submodules() (+1 more)

### Community 44 - "services"
Cohesion: 0.09
Nodes (21): bypasses, file, name, reload, whitelist, path, metadata, type (+13 more)

### Community 45 - "Model"
Cohesion: 0.10
Nodes (6): cmd_validate(), environment(), host_port(), Model, server_origin(), local_only()

### Community 46 - "stage_for_run"
Cohesion: 0.11
Nodes (11): bridge_gateway(), judge_env(), judge_in_containers(), judge_reach_problem(), reachable(), same_server(), key(), stage_for_run() (+3 more)

### Community 47 - "Any"
Cohesion: 0.17
Nodes (5): _frame(), mcp_allows(), _seconds(), TaskError, _text()

### Community 48 - "TaskEnvironmentProvider"
Cohesion: 0.10
Nodes (3): register(), TaskEnvironment, TaskEnvironmentProvider

### Community 49 - "TaskError"
Cohesion: 0.15
Nodes (4): _frame(), _seconds(), TaskError, _text()

### Community 50 - "DevTask"
Cohesion: 0.16
Nodes (8): covered(), DevTask, _holds_artifacts(), _place(), _spelled(), task_for(), _unwrap(), _wrapper()

### Community 51 - "agy-gemini/serve.py"
Cohesion: 0.10
Nodes (11): configure(), custom_model(), final_message(), mcp_tools(), model_slug(), prompt_input(), read_stream(), resume_wait() (+3 more)

### Community 52 - "git_output"
Cohesion: 0.11
Nodes (7): git_output(), GitFailed, GitSaid, _hash_objects(), _own_repository(), _stdin_path(), Unreadable

### Community 53 - "Path"
Cohesion: 0.17
Nodes (8): competition_clone(), flagged(), _git(), _gitlinks(), _is_toplevel(), repository_root(), _version(), vendored()

### Community 54 - "private_env_file"
Cohesion: 0.15
Nodes (9): private_env_file(), private_root(), gone(), egress_root(), kit_root(), register(), registry_root(), unregister() (+1 more)

### Community 55 - "._session"
Cohesion: 0.17
Nodes (9): _abort(), frames(), malformed(), pay(), relay(), reply(), settle(), slot() (+1 more)

### Community 57 - "build"
Cohesion: 0.15
Nodes (9): build(), build_key(), builder_image(), Bundle, prepare(), Prepared, _script(), Source (+1 more)

### Community 59 - "runtime"
Cohesion: 0.14
Nodes (7): loopback_tls_problem(), model_base_url_flag_problem(), model_endpoint(), model_server_problem(), runtime(), SetupError, url_problem()

### Community 60 - "docker"
Cohesion: 0.12
Nodes (10): remove_task_projects(), check(), build_env(), container_alive(), docker(), docker_env(), _ensure_egress_base(), ensure_image() (+2 more)

### Community 62 - ".stream"
Cohesion: 0.13
Nodes (5): CutOff, OutOfTime, stream_error(), StreamBadRequest, StreamCut

### Community 63 - "Members"
Cohesion: 0.12
Nodes (5): Members, members_problem(), _read_members(), _resolve(), _run()

### Community 65 - ".stream"
Cohesion: 0.13
Nodes (5): CutOff, OutOfTime, stream_error(), StreamBadRequest, StreamCut

### Community 66 - "Any"
Cohesion: 0.17
Nodes (4): agent_timeout(), task_agent_timeout(), task_collect_hooks(), _toml()

### Community 76 - "stage"
Cohesion: 0.17
Nodes (8): BuildError, _check_places(), _copy(), _mark(), _refuse_inside(), stage(), work_dir(), _build()

### Community 77 - "capture"
Cohesion: 0.17
Nodes (7): capture(), compare(), _git_part(), listing(), _parse_find(), roots(), within_limits()

### Community 78 - "litellm_settings"
Cohesion: 0.13
Nodes (14): general_settings, master_key, drop_params, model, vertex_location, vertex_project, litellm_settings, callbacks (+6 more)

### Community 81 - "MCPServer"
Cohesion: 0.13
Nodes (3): MCPServer, solve(), unique_name()

### Community 84 - "MCPServer"
Cohesion: 0.13
Nodes (3): MCPServer, solve(), unique_name()

### Community 89 - "task_env/__init__.py"
Cohesion: 0.18
Nodes (3): _post(), _run(), _upload()

### Community 90 - "base_url_problem"
Cohesion: 0.29
Nodes (3): is_public(), base_url_problem(), public_host_problem()

### Community 91 - "Any"
Cohesion: 0.08
Nodes (14): build_image(), guarded(), harbor(), HarborFailed, harness_at_start(), _has_content(), never_started(), recorded_tasks() (+6 more)

### Community 99 - "live"
Cohesion: 0.18
Nodes (7): sweep_dead_ups(), gone(), sweep_leftovers(), sweep_secrets(), _alive(), live(), _process_started()

### Community 100 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 101 - "Cancelled"
Cohesion: 0.15
Nodes (6): Cancelled, _final(), run(), serve_forever(), on_connect(), _session()

### Community 102 - "run_process"
Cohesion: 0.17
Nodes (7): Finished, lines(), run_process(), pump_err(), pump_out(), _stop(), time_share()

### Community 104 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 105 - "run_process"
Cohesion: 0.17
Nodes (7): Finished, lines(), run_process(), pump_err(), pump_out(), _stop(), time_share()

### Community 107 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 108 - "Cancelled"
Cohesion: 0.15
Nodes (6): Cancelled, _final(), run(), serve_forever(), on_connect(), _session()

### Community 110 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 111 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 112 - "Cancelled"
Cohesion: 0.15
Nodes (6): Cancelled, _final(), run(), serve_forever(), on_connect(), _session()

### Community 113 - "run_process"
Cohesion: 0.17
Nodes (7): Finished, lines(), run_process(), pump_err(), pump_out(), _stop(), time_share()

### Community 114 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 115 - "Cancelled"
Cohesion: 0.15
Nodes (6): Cancelled, _final(), run(), serve_forever(), on_connect(), _session()

### Community 117 - ".run"
Cohesion: 0.15
Nodes (4): bound_reads(), collect(), _bounded_output(), neutral_names()

### Community 118 - "key_lines"
Cohesion: 0.20
Nodes (4): crlf_scripts(), _generated(), key_lines(), register_up()

### Community 119 - "egress.py"
Cohesion: 0.05
Nodes (26): bound(), copy_body(), copy(), sent(), header_fields(), hello_name(), host_port(), listen() (+18 more)

### Community 120 - "run_process"
Cohesion: 0.17
Nodes (7): Finished, lines(), run_process(), pump_err(), pump_out(), _stop(), time_share()

### Community 121 - "._upload"
Cohesion: 0.13
Nodes (3): _discard_local(), Executor, _local_copy()

### Community 122 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 123 - "_read_request"
Cohesion: 0.23
Nodes (4): BadRequest, _chunked(), _fields(), _read_request()

### Community 124 - "Cancelled"
Cohesion: 0.15
Nodes (6): Cancelled, _final(), run(), serve_forever(), on_connect(), _session()

### Community 125 - "hashlib"
Cohesion: 0.33
Nodes (3): blob_id(), dev_set_digest(), file_blob_id()

### Community 126 - "run_process"
Cohesion: 0.17
Nodes (7): Finished, lines(), run_process(), pump_err(), pump_out(), _stop(), time_share()

### Community 127 - "tasks"
Cohesion: 0.17
Nodes (11): tasks, deliverables, domain, final_message, grading, id, tasks_repo, tasks_revision (+3 more)

### Community 128 - "Outcome"
Cohesion: 0.17
Nodes (4): _cut(), _head(), observe(), Outcome

### Community 129 - "Any"
Cohesion: 0.20
Nodes (6): _final(), mcp_allows(), run(), serve_forever(), on_connect(), _session()

### Community 130 - "run_process"
Cohesion: 0.20
Nodes (6): Finished, lines(), run_process(), pump_err(), pump_out(), _stop()

### Community 131 - "bundle_excluded"
Cohesion: 0.27
Nodes (5): bundle_excluded(), _listing(), _unreadable(), _walked_files(), too_deep()

### Community 133 - "sweep"
Cohesion: 0.24
Nodes (5): created_epoch(), docker_answers(), sweep(), _sweep_egress_copies(), _sweep_task_projects()

### Community 135 - "local-model/submission.yaml"
Cohesion: 0.22
Nodes (8): env, COMPACT_AT_TOKENS, MAX_OUTPUT_TOKENS, install, model_api, model_base_url, name, serve

### Community 136 - "._stages"
Cohesion: 0.25
Nodes (3): _docker_failed(), locked(), log_tail()

### Community 137 - "check"
Cohesion: 0.25
Nodes (3): check(), read_env_file(), stops_on_signals()

### Community 139 - ".logs"
Cohesion: 0.25
Nodes (3): _capped(), _last_line(), _unread()

### Community 141 - "agy-gemini/submission.yaml"
Cohesion: 0.29
Nodes (6): env, AGY_EFFORT, install, model_api, name, serve

### Community 143 - "custom-openai/submission.yaml"
Cohesion: 0.29
Nodes (6): env, COMPACT_AT_TOKENS, install, model_api, name, serve

### Community 146 - "_stage_git"
Cohesion: 0.33
Nodes (3): _copy_objects(), _stage_git(), _tree_bytes()

### Community 148 - "cloudflared.yml"
Cohesion: 0.33
Nodes (5): credentials-file, ingress, hostname, service, tunnel

### Community 150 - "hermes-opus/submission.yaml"
Cohesion: 0.40
Nodes (4): install, model_api, name, serve

### Community 151 - "plugin.yaml"
Cohesion: 0.40
Nodes (4): description, kind, name, version

### Community 153 - "minimal/submission.yaml"
Cohesion: 0.40
Nodes (4): install, model_api, name, serve

### Community 154 - "node-protocol/submission.yaml"
Cohesion: 0.40
Nodes (4): install, model_api, name, serve

### Community 155 - "pi-opus/submission.yaml"
Cohesion: 0.40
Nodes (4): install, model_api, name, serve

### Community 156 - "plan-verify/submission.yaml"
Cohesion: 0.40
Nodes (4): install, model_api, name, serve

### Community 159 - "services"
Cohesion: 0.50
Nodes (3): volumes, services, harbor-docker-egress-control-sidecar

## Knowledge Gaps
- **21 isolated node(s):** `plebench`, `PLE Announcement Blog Post`, `PLE Contribution Guidelines`, `Contributor Covenant Code of Conduct`, `Multi-Format Engineering Deliverables` (+16 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 1486 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **63 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ServeAgent` connect `ServeAgent` to `Any`, `check.py`, `._capture`, `.run`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **What connects `plebench`, `PLE Announcement Blog Post`, `PLE Contribution Guidelines` to the rest of the system?**
  _21 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `artifacts.py` be split into smaller, more focused modules?**
  _Cohesion score 0.08710801393728224 - nodes in this community are weakly interconnected._
- **Why does `Agent` connect `Agent` to `.compact`, `.stream`, `local-model/serve.py`, `Reply`, `.run_tool`, `MCPServer`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._
- **Should `export.py` be split into smaller, more focused modules?**
  _Cohesion score 0.06377151799687011 - nodes in this community are weakly interconnected._
- **Why does `Relay` connect `Relay` to `Outcome`, `._failure`, `Any`, `.run`, `._session`, `._upload`, `_Run`, `check.py`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._
- **Should `Path` be split into smaller, more focused modules?**
  _Cohesion score 0.06041986687147977 - nodes in this community are weakly interconnected._