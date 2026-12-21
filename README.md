![Saket Kumar | DevOps and platform engineering](banner.svg)

<p align="center">
<a href="https://saketaj018.github.io/"><img alt="Explore my portfolio" src="https://img.shields.io/badge/Portfolio-6%20live%20projects-2858ED?style=for-the-badge"></a>
<a href="https://www.linkedin.com/in/saket-kumar-943095123/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Saket%20Kumar-1265AF?style=for-the-badge"></a>
<a href="https://leetcode.com/u/saketrock018/"><img alt="LeetCode · saketrock018" src="https://img.shields.io/badge/LeetCode-saketrock018-FFA116?style=for-the-badge"></a>
</p>

I’m a DevOps engineer in Pune. I operate production **EKS and GKE** clusters, automate releases with **Argo CD** and **GitHub Actions**, and investigate incidents using metrics, logs and traces.

## Rust tools for site reliability

| Project | What you can test |
| --- | --- |
| [**DrainWise ↗**](https://saketaj018.github.io/drainwise/) · [Source](https://github.com/saketaj018/drainwise) | Can the remaining Kubernetes nodes absorb a drained node’s pods? This offline planner checks CPU, memory and zone constraints, then backtracks when a placement blocks another pod. |
| [**BurnScope ↗**](https://saketaj018.github.io/burnscope/) · [Source](https://github.com/saketaj018/burnscope) | Is a service spending its error budget too quickly? This streaming monitor compares four time windows, flags fast and slow burn, and detects gaps in telemetry. |

Both dashboards run Rust in your browser through WebAssembly. Choose a scenario, adjust the inputs and download a JSON report. The same engines are available as command-line tools.

## Interactive labs

Try a failure scenario, change one setting and see how the system responds. All four demos run in your browser with simulated data.

<table>
<tr>
<td width="50%" valign="top">

[![KubeRollout](kube-rollout.svg)](https://saketaj018.github.io/kube-rollout/)

What happens if every new pod fails its readiness probe? Adjust surge capacity and export a Deployment manifest.

[**Open lab ↗**](https://saketaj018.github.io/kube-rollout/) · [Source code](https://github.com/saketaj018/kube-rollout)

</td>
<td width="50%" valign="top">

[![KubeScale](kube-scale.svg)](https://saketaj018.github.io/kube-scale/)

Send a traffic burst through an autoscaling simulation. Find the replica ceiling and export an HPA manifest.

[**Open lab ↗**](https://saketaj018.github.io/kube-scale/) · [Source code](https://github.com/saketaj018/kube-scale)

</td>
</tr>
<tr>
<td width="50%" valign="top">

[![Pulse Triage](pulse-triage.svg)](https://saketaj018.github.io/pulse-triage/)

Trace a slowdown across three services and tune a detector to ignore isolated spikes.

[**Open lab ↗**](https://saketaj018.github.io/pulse-triage/) · [Source code](https://github.com/saketaj018/pulse-triage)

</td>
<td width="50%" valign="top">

[![Forecast Gate](forecast-gate.svg)](https://saketaj018.github.io/forecast-gate/)

Shift the traffic peak and see when a trained model loses to yesterday’s forecast.

[**Open lab ↗**](https://saketaj018.github.io/forecast-gate/) · [Source code](https://github.com/saketaj018/forecast-gate)

</td>
</tr>
</table>

## Production experience

| Area | Hands-on experience |
| --- | --- |
| Kubernetes operations | Cluster migrations, Helm releases, ingress routing and namespace access |
| Delivery | Argo CD reconciliation, reusable GitHub Actions workflows and Jenkins shared libraries |
| Infrastructure | Terraform modules, Ansible playbooks and Linux build agents |
| Reliability | Prometheus alerts, Grafana dashboards, Datadog traces and blameless incident reviews |
| Developer tools | Python, Bash and Groovy automation, React and TypeScript portal plugins |
