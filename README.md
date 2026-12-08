<h1 align="center">proofofbots</h1>

<p align="center">
  Research and resources on the tracking, bot detection and anti-fraud services the web runs on.
</p>

<p align="center">
  How they fingerprint, what they collect, what the signals actually prove.<br />
  Everything reproducible from a pinned build, with the limits written down.
</p>

---

### Projects

<table>
  <tr>
    <td width="90" align="center" valign="middle">
      <a href="https://github.com/proofofbots/fingerprint-pro-internals">
        <img src="https://raw.githubusercontent.com/proofofbots/fingerprint-pro-internals/main/docs/logo-mark.svg" width="56" alt="Fingerprint Pro Internals" />
      </a>
    </td>
    <td valign="middle">
      <a href="https://github.com/proofofbots/fingerprint-pro-internals"><b>fingerprint-pro-internals</b></a><br />
      Fingerprint Pro v4, deobfuscated and documented. 143 signals named, the obfuscated bundle
      unpacked, the binary wire format decoded, every collector runnable on its own.<br />
      <a href="https://proofofbots.github.io/fingerprint-pro-internals/">Docs</a> ·
      <a href="https://proofofbots.github.io/fingerprint-pro-internals/explorer.html">Live explorer</a> ·
      <a href="https://proofofbots.github.io/fingerprint-pro-internals/reference/signals.html">Signal map</a>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="middle">
      <samp>02</samp>
    </td>
    <td valign="middle">
      <a href="https://github.com/proofofbots/web-re-toolkit"><b>web-re-toolkit</b></a><br />
      Tooling for reversing obfuscated web bundles. Deobfuscation passes, instrumentation hooks
      and the workflow used for the teardowns here.<br />
      <a href="https://proofofbots.github.io/web-re-toolkit/">Docs</a>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="middle">
      <samp>03</samp>
    </td>
    <td valign="middle">
      <a href="https://proofofbots.github.io/web-re-toolkit/guides/akamai/"><b>akamai solver</b></a><br />
      Akamai Bot Manager sensor data, taken apart and rebuilt step by step.<br />
      <a href="https://proofofbots.github.io/web-re-toolkit/guides/akamai/">Guide</a>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="middle">
      <samp>04</samp>
    </td>
    <td valign="middle">
      <a href="https://proofofbots.github.io/web-re-toolkit/guides/kasada/"><b>kasada solver</b></a><br />
      Kasada Bot Defence solver<br />
      <a href="https://proofofbots.github.io/web-re-toolkit/guides/kasada/">Guide</a>
    </td>
  </tr>
  <tr>
    <td width="90" align="center" valign="middle">
      <samp>05</samp>
    </td>
    <td valign="middle">
      <a href="https://github.com/proofofbots/cloudflare-challenge-solver"><b>cloudflare challenge solver</b></a><br />
      CloudFlare Challenge Solver<br />
      <a href="https://github.com/proofofbots/cloudflare-challenge-solver/raw/main/images/leaderboard.png">20K Rps</a>
    </td>
  </tr>
</table>

<sub>Rows fill in as each teardown ships. Nothing is announced before it is reproducible.</sub>

---

### PGP

<table>
  <tr>
    <td valign="middle"><sub>UID</sub></td>
    <td valign="middle"><code>proofofbots &lt;proofofbot@pm.me&gt;</code></td>
  </tr>
  <tr>
    <td valign="middle"><sub>FINGERPRINT</sub></td>
    <td valign="middle"><code>1773 1743 DED0 58C5 AFD9 C2CF CE5E 01BD 4E25 92C1</code></td>
  </tr>
  <tr>
    <td valign="middle"><sub>ALGORITHM</sub></td>
    <td valign="middle"><code>ed25519</code>, created 2026-08-15</td>
  </tr>
</table>

```console
$ curl -sL https://raw.githubusercontent.com/proofofbots/proofofbots/main/README.md | gpg --import
$ gpg --fingerprint proofofbot@pm.me
```

Compare the printed fingerprint against the one above before you trust the key. Fetching it over
the same channel as this page proves nothing on its own.

<details>
<summary>Public key block</summary>

```
-----BEGIN PGP PUBLIC KEY BLOCK-----

mDMEaoCCCRYJKwYBBAHaRw8BAQdAbVlQJWopN5k0NFbGuomlpUNRGwmHLogNocab
bgv3Tdy0HnByb29mb2Zib3RzIDxwcm9vZm9mYm90QHBtLm1lPoivBBMWCgBXFiEE
F3MXQ97QWMWv2cLPzl4BvU4lksEFAmqAggkbFIAAAAAABAAObWFudTIsMi41KzEu
MTIsMCwzAhsDBQsJCAcCAiICBhUKCQgLAgQWAgMBAh4HAheAAAoJEM5eAb1OJZLB
eTIA/1XAL2mJrRWSbnojbZe6lt73dtEw9okgsFK+/yu3VBJPAP9L279LMRN7QiHi
VNliFeVop9bQg4SCaWJf5AVx7P+LAg==
=JQPW
-----END PGP PUBLIC KEY BLOCK-----
```

</details>
