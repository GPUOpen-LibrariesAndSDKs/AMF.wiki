#### Advanced Micro Devices

## GPU and APU HW Features and Support

#### Hardware Features / Support Tables

---

### Disclaimer

The information presented in this document is for informational purposes only and may contain technical inaccuracies, omissions, and typographical errors. The information contained herein is subject to change and may be rendered inaccurate for many reasons, including but not limited to product and roadmap changes, component and motherboard version changes, new model and/or product releases, product differences between differing manufacturers, software changes, BIOS flashes, firmware upgrades, or the like. Any computer system has risks of security vulnerabilities that cannot be completely prevented or mitigated. AMD assumes no obligation to update or otherwise correct or revise this information. However, AMD reserves the right to revise this information and to make changes from time to time to the content hereof without obligation of AMD to notify any person of such revisions or changes. THIS INFORMATION IS PROVIDED ‘AS IS.” AMD MAKES NO REPRESENTATIONS OR WARRANTIES WITH RESPECT TO THE CONTENTS HEREOF AND ASSUMES NO RESPONSIBILITY FOR ANY INACCURACIES, ERRORS, OR OMISSIONS THAT MAY APPEAR IN THIS INFORMATION. AMD SPECIFICALLY DISCLAIMS ANY IMPLIED WARRANTIES OF NON-INFRINGEMENT, MERCHANTABILITY, OR FITNESS FOR ANY PARTICULAR PURPOSE. IN NO EVENT WILL AMD BE LIABLE TO ANY PERSON FOR ANY RELIANCE, DIRECT, INDIRECT, SPECIAL, OR OTHER CONSEQUENTIAL DAMAGES ARISING FROM THE USE OF ANY INFORMATION CONTAINED HEREIN, EVEN IF AMD IS EXPRESSLY ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

AMD, the AMD Arrow logo, and combinations thereof are trademarks of Advanced Micro Devices, Inc. Other product names used in this publication are for identification purposes only and may be trademarks of their respective companies.

© 2025 Advanced Micro Devices, Inc. All rights reserved.

---

## AMD GPU multimedia hardware features

|      Name      |   Code name   | VCN version | Number of VCNs |  Comments   |
| :------------: | :-----------: | :---------: | :------------: | :---------: |
| **Radeon RX**  |               |             |                |             |
|    RX 53xx     |    Navi14     |   VCN 2.0   |       1        |             |
|    RX 55xx     |    Navi14     |   VCN 2.0   |       1        |             |
|    RX 56xx     |    Navi10     |   VCN 2.0   |       1        |             |
|    RX 57xx     |    Navi10     |   VCN 2.0   |       1        |             |
|    RX 63xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|    RX 64xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|    RX 65xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|    RX 66xx     |    Navi23     |   VCN 3.0   |       1        |             |
|    RX 67xx     |    Navi22     |   VCN 3.0   |       1        |             |
|    RX 68xx     |    Navi21     |   VCN 3.0   |       2        |             |
|    RX 69xx     |    Navi21     |   VCN 3.0   |       2        |             |
|    RX 75xx     |    Navi33     |   VCN 4.0   |       1        |             |
|    RX 76xx     |    Navi33     |   VCN 4.0   |       1        |             |
|    RX 77xx     |    Navi32     |   VCN 4.0   |       2        |             |
|    RX 78xx     |    Navi32     |   VCN 4.0   |       2        |             |
|    RX 79xx     |    Navi31     |   VCN 4.0   |       2        |             |
|    RX 906x     |    Navi44     |   VCN 5.0   |       1        |             |
|    RX 907x     |    Navi48     |   VCN 5.0   |       1        |             |
| **Radeon Pro** |               |             |                |             |
|     V 520      |    Navi12     |   VCN 2.0   |       1        |             |
|     W 53xx     |    Navi14     |   VCN 2.0   |       1        |             |
|     W 55xx     |    Navi14     |   VCN 2.0   |       1        |             |
|     W 56xx     |    Navi10     |   VCN 2.0   |       1        |             |
|     W 57xx     |    Navi10     |   VCN 2.0   |       1        |             |
|     V 620      |    Navi21     |   VCN 3.0   |       2        |             |
|     W 63xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|     W 64xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|     W 65xx     |    Navi24     |   VCN 3.0   |       1        | Decode only |
|     W 66xx     |    Navi23     |   VCN 3.0   |       1        |             |
|     W 67xx     |    Navi22     |   VCN 3.0   |       1        |             |
|     W 68xx     |    Navi21     |   VCN 3.0   |       2        |             |
|     V 710      |    Navi32     |   VCN 4.0   |       2        |             |
|     W 75xx     |    Navi33     |   VCN 4.0   |       1        |             |
|     W 76xx     |    Navi33     |   VCN 4.0   |       1        |             |
|     W 77xx     |    Navi32     |   VCN 4.0   |       2        |             |
|     W 78xx     |    Navi32     |   VCN 4.0   |       2        |             |
|     W 79xx     |    Navi31     |   VCN 4.0   |       2        |             |
|    **APU**     |               |             |                |             |
|   Ryzen 5xxx   |    Cezanne    |   VCN 2.0   |       1        |             |
|   Ryzen 6xxx   |   Rembrandt   |   VCN 3.1   |       1        |             |
|   Ryzen 7xxx   |    Raphael    |   VCN 3.1   |       1        |             |
|   Ryzen 8xxx   |    Phoenix    |   VCN 4.0   |       1        |             |
|   Ryzen 9xxx   | Granite Ridge |   VCN 3.0   |       1        |             |

### Codecs 

All codecs are 4:2:0

AV1 encoder supported in one VCN instance only, except Strix Halo where it is supported on both.


|   VCN    | Decode |           |           |              | Encode |           |           |
| :------: | :----: | :-------: | :-------: | :----------: | :----: | :-------: | :-------: |
|          | *AVC*  |  *HEVC*   |   *VP9*   |    *AV1*     | *AVC*  |  *HEVC*   |   *AV1*   |
|   2.0    | 8b: 4K | 8,10b: 8K | 8,10b: 8K |     N/A      | 8b: 4K | 8,10b: 4K |    N/A    |
| 3.0, 3.1 | 8b: 4K | 8,10b: 8K | 8,10b: 8K |  8,10b: 8K   | 8b: 4K | 8,10b: 8K |    N/A    |
|   4.0    | 8b: 4K | 8,10b: 8K | 8,10b: 8K | 8,10,12b: 8K | 8b: 4K | 8,10b: 8K | 8,10b: 8K |
|   5.0    | 8b: 4K | 8,10b: 8K | 8,10b: 8K | 8,10,12b: 8K | 8b: 4K | 8,10b: 8K | 8,10b: 8K |
