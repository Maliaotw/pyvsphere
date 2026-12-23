# pyvsphere

連上 vCenter，一次抓回所有 ESXi 主機、虛擬機、Datastore、網路與 Cluster 的資訊，整理成 Python dict 的小套件。

- **一次抓全部**：`Vsphere.get()` 依序抓 Datastore、ESXi 主機、虛擬機，主機和虛擬機的細節用多執行緒平行抓。
- **整理成 CMDB 好用的格式**：`clean()` 把主機對到 Cluster、網路（Port Group）、Datastore，把虛擬機對到所在主機，並算出 IP、MAC、硬碟總容量。
- **重用 Ansible 的 VMware 模組**：不用自己寫 pyVmomi 查詢，直接呼叫 Ansible 2.9 的 `vmware_*_info` 模組邏輯（用一個假的 `AnsibleModule` 接起來）。
- **給資產系統用**：這是我在 [XCMDB](https://github.com/Maliaotw/XCMDB) 裡定期同步 vSphere 資源用的元件。

技術：Python 3.6+、pyVmomi、Ansible 2.9 VMware 模組、`concurrent.futures`。

---

## 快速開始

已發佈到 PyPI（目前是 0.0.7 版）：

```bash
pip install pyvsphere
```

```python
from pyvsphere import Vsphere, VcenterConfig

config = VcenterConfig(hostname="vCenter 位址", username="帳號", password="密碼")
vsphere = Vsphere(config)

vsphere.get()     # 抓 Datastore、ESXi 主機、虛擬機
vsphere.clean()   # 整理關聯，產生 cluster、network

vsphere.cluster     # {cluster 名稱: {'name', 'network'}}
vsphere.network     # {port group 名稱: {...}}
vsphere.datastores  # {datastore 名稱: {...}}
vsphere.hosts       # {ESXi 主機: {...}}
vsphere.vms         # {虛擬機名稱: {..., 'ip_address', 'mac_address', 'capacity'}}
```

`VcenterConfig` 預設不驗證 SSL 憑證、連 443 port，可以用 `validate_certs`、`port` 改。

也可以單獨呼叫各個查詢，例如：

```python
vsphere.vmware.vmware_host_facts(esxi_hostname="ESXi 主機")
vsphere.vmware.vmware_vswitch_facts(esxi_hostname="ESXi 主機")
```

---

## 專案結構

```
pyvsphere/
  vsphere.py                     Vsphere：抓取、平行處理、整理關聯
  vcenter.py                     VcenterConfig：vCenter 連線設定
  mymodule.py                    假的 AnsibleModule，讓 Ansible 模組能當函式庫用
  vmware_*_facts.py / *_info.py  包 Ansible 的 vm、guest、host、datastore、portgroup、
                                 vswitch、resource pool、guest disk 查詢
setup.py / makefile              打包與發佈到 PyPI
```

## 狀態

2021 年寫的版本。

- 綁定 `ansible==2.9.2`：用到 `ansible.modules.cloud.vmware` 的內部類別，新版 Ansible 已經把這些模組搬到 `community.vmware`，裝新版會 import 失敗。
- 主機是從 Resource Pool 找出來的，只列有記憶體保留量的 Resource Pool 所屬主機。
- `clean()` 會略過沒有 Guest OS 類型的虛擬機（放在 `exclude_vm`）。
