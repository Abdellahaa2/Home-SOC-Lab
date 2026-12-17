\# Lab Architecture



```text

+---------------------------+          +---------------------------+

|      Kali Linux VM        |          |     Windows Endpoint      |

|  (Attacker / Testing)     |          |  (Victim / Telemetry)     |

|                           |  Lab LAN |                           |

|  - Nmap                   |--------->|  - Sysmon (ID 1, 3)       |

|  - Hydra                  |          |  - Security Log (4625)    |

|  - SQLi payloads / curl   |          |  - Mini-SIEM v5.0         |

|                           |          |  - SOC\_Alerts.txt         |

+---------------------------+          |  - index.html dashboard   |

&#x20;                                      +---------------------------+

&#x20;                                                   |

&#x20;                                                   | Web access logs

&#x20;                                                   v

&#x20;                                      +---------------------------+

&#x20;                                      | WebLog Threat Analyzer    |

&#x20;                                      | (Python CLI + report.html)|

&#x20;                                      +---------------------------+

