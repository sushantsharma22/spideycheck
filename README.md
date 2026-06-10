```python
from pathlib import Path
print(Path('/home/oai/skills/docs/skill.md').read_text()[:4000])
print('---SPREADSHEETS---')
print(Path('/home/oai/skills/spreadsheets/skill.md').read_text()[:4000])

```

```python
import os, pathlib, json, textwrap, itertools
for root, dirs, files in os.walk('/home/oai/skills'):
    print(root, files[:5])
    if root.count(os.sep) > 4:
        dirs[:] = []
    if root == '/home/oai/skills':
        print('dirs', dirs)
    # limit
    # break

```

```python
from pathlib import Path
for p in ['/home/oai/skills/docx/SKILL.md','/home/oai/skills/spreadsheets/SKILL.md','/home/oai/skills/pdfs/SKILL.md']:
    txt=Path(p).read_text()
    print(f'===== {p} =====')
    print(txt[:6000])
    print()

```

```python
import pandas as pd, os, textwrap, json
paths = {
    'protocol': '/mnt/data/file-FRjZhCa4Jh22g4Q1F8iQCZ-trial_protocol_synopsis.csv',
    'trial': '/mnt/data/file-DkE92oNk6nZhoHAxzbAtep-phase3_trial_data.csv',
    'site_log': '/mnt/data/file-UyHxrRsZshHWpkGa9bQx4c-site_enrollment_log.csv',
    'note': '/mnt/data/file-5WBGGvNMwK1qApEve5fFvV-monitoring_note.pdf'
}
for k,p in paths.items():
    print(k, os.path.exists(p), os.path.getsize(p))
    if k!='note':
        df = pd.read_csv(p)
        print(df.head())
        print(df.columns)
        print(df.shape)
        print()

```

```python
protocol = pd.read_csv(paths['protocol'])
pd.set_option('display.max_rows', 100)
print(protocol)

```

```python
import pandas as pd, numpy as np
trial = pd.read_csv(paths['trial'])
site_log = pd.read_csv(paths['site_log'])
# compute per-site means by arm among non-missing hba1c_change
comp = trial.dropna(subset=['hba1c_change']).copy()
site_effects = comp.groupby(['site_id','treatment_arm'])['hba1c_change'].agg(['mean','std','count'])
site_effects

```

```python
from scipy import stats
rows=[]
for site, sdf in comp.groupby('site_id'):
    a = sdf[sdf.treatment_arm=='DX24']['hba1c_change'].dropna()
    b = sdf[sdf.treatment_arm=='Placebo']['hba1c_change'].dropna()
    mean_diff = a.mean()-b.mean()
    # Welch SE
    se = np.sqrt(a.var(ddof=1)/len(a) + b.var(ddof=1)/len(b))
    # Welch df
    va=a.var(ddof=1); vb=b.var(ddof=1); na=len(a); nb=len(b)
    df=(va/na+vb/nb)**2/((va**2)/((na**2)*(na-1)) + (vb**2)/((nb**2)*(nb-1)))
    tcrit=stats.t.ppf(0.975,df)
    ci=(mean_diff-tcrit*se, mean_diff+tcrit*se)
    rows.append((site,mean_diff,se,df,*ci,len(a)+len(b),sdf['dropout_status'].eq('Dropout').sum()))
site_df=pd.DataFrame(rows,columns=['site_id','effect','se','df','lcl','ucl','n_obs','dropouts_total?'])
site_df.sort_values('effect')

```

```python
site_log[['site_id','site_treatment_effect']].sort_values('site_treatment_effect')

```

```python
import PyPDF2, re, os, textwrap
pdf_path=paths['note']
reader=PyPDF2.PdfReader(pdf_path)
print('pages', len(reader.pages))
for i,page in enumerate(reader.pages[:5]):
    txt=page.extract_text()
    print('--- page',i+1,'---')
    print(txt[:4000])
    print()

```

```python
import importlib, pkgutil, sys
mods=[m.name for m in pkgutil.iter_modules() if 'pdf' in m.name.lower()][:50]
mods[:50], len(mods)

```

```python
import pypdf, re, os, textwrap
reader=pypdf.PdfReader(pdf_path)
print('pages', len(reader.pages))
for i,page in enumerate(reader.pages[:10]):
    txt=page.extract_text()
    print('--- page',i+1,'---')
    print(txt[:5000])
    print()

```

```python
import pypdf, re, os, textwrap
pdf_path=paths['note']
reader=pypdf.PdfReader(pdf_path)
print('pages', len(reader.pages))
for i,page in enumerate(reader.pages[:10]):
    txt=page.extract_text()
    print('--- page',i+1,'---')
    print(txt[:5000])
    print()

```

```python
trial = pd.read_csv(paths['trial'])
site_log = pd.read_csv(paths['site_log'])
print('trial N', trial.shape[0], 'unique subjects', trial['subject_id'].nunique())
print('site log randomized sum', site_log['randomized_n'].sum())
print('site log completers sum', site_log['completers_n'].sum(), 'dropout sum', site_log['dropout_n'].sum())
print('site log sites', site_log['site_id'].nunique())
print(trial['site_id'].value_counts().sort_index())
print(site_log[['site_id','randomized_n','completers_n','dropout_n']])

```

```python
trial['dropout_status'].value_counts(dropna=False), trial['dropout_status'].isna().sum()

```

```python
drop_by_site = trial.groupby('site_id')['dropout_status'].value_counts().unstack(fill_value=0)
drop_by_site

```

```python
comp = trial.dropna(subset=['hba1c_change']).copy()
for arm in comp['treatment_arm'].unique():
    s=comp.loc[comp.treatment_arm==arm,'hba1c_change']
    print(arm, len(s), s.mean(), s.std(ddof=1))
dx = comp.loc[comp.treatment_arm=='DX24','hba1c_change']
pl = comp.loc[comp.treatment_arm=='Placebo','hba1c_change']
pooled = np.sqrt(((len(dx)-1)*dx.var(ddof=1) + (len(pl)-1)*pl.var(ddof=1)) / (len(dx)+len(pl)-2))
overall_sd = comp['hba1c_change'].std(ddof=1)
print('pooled', pooled, 'overall', overall_sd)
print('effect', dx.mean()-pl.mean())
print('n arm', len(dx), len(pl))

```

```python
def pooled_sd_by_arm(df):
    comp=df.dropna(subset=['hba1c_change'])
    dx=comp.loc[comp.treatment_arm=='DX24','hba1c_change']
    pl=comp.loc[comp.treatment_arm=='Placebo','hba1c_change']
    pooled=np.sqrt(((len(dx)-1)*dx.var(ddof=1)+(len(pl)-1)*pl.var(ddof=1))/(len(dx)+len(pl)-2))
    eff=dx.mean()-pl.mean()
    return {'n_dx':len(dx),'n_pl':len(pl),'effect':eff,'pooled_sd':pooled,'overall_sd':comp['hba1c_change'].std(ddof=1)}
full = pooled_sd_by_arm(trial)
no_s07 = pooled_sd_by_arm(trial[trial.site_id!='S07'])
full, no_s07

```

```python
from math import ceil
from scipy.stats import norm
alpha=0.05
power=0.90
z_alpha=norm.ppf(1-alpha/2)
z_beta=norm.ppf(power)
drop = (trial['dropout_status']=='Dropout').mean()
for name,res in [('A',full),('B',no_s07)]:
    delta=abs(res['effect']); sigma=res['pooled_sd']
    raw=2*(z_alpha+z_beta)**2 * sigma**2 / delta**2
    infl=raw/(1-drop)
    print(name, delta,sigma,raw,infl,ceil(infl),ceil(infl)*2)

```

```python
from scipy import stats
def overall_effect(df):
    comp = df.dropna(subset=['hba1c_change'])
    dx = comp.loc[comp.treatment_arm=='DX24','hba1c_change']
    pl = comp.loc[comp.treatment_arm=='Placebo','hba1c_change']
    eff = dx.mean()-pl.mean()
    # Welch SE and p
    va=dx.var(ddof=1); vb=pl.var(ddof=1); na=len(dx); nb=len(pl)
    se=np.sqrt(va/na + vb/nb)
    t = eff/se
    dfwelch=(va/na + vb/nb)**2 / ((va**2)/((na**2)*(na-1)) + (vb**2)/((nb**2)*(nb-1)))
    p = 2*stats.t.sf(abs(t), dfwelch)
    return {'N_analyzed':len(comp), 'N_randomized':len(df), 'effect':eff,'se':se,'p':p,'df':dfwelch,
            'mean_dx':dx.mean(),'mean_pl':pl.mean(),'n_dx':na,'n_pl':nb}
loso=[]
for site in sorted(trial['site_id'].unique()):
    res = overall_effect(trial[trial.site_id != site])
    res['excluded_site_id']=site
    loso.append(res)
loso_df=pd.DataFrame(loso)
loso_df.sort_values('p').head(), overall_effect(trial)

```

```python
loso_df[['excluded_site_id','N_randomized','N_analyzed','effect','se','p']].sort_values('excluded_site_id')

```

```python
site_log[site_log['irb_approval_date'].isna()]

```

```python
# patient-level site effects
pl_effect = site_df[['site_id','effect']].rename(columns={'effect':'patient_effect'})
merge = site_log[['site_id','site_treatment_effect']].merge(pl_effect, on='site_id')
merge['diff']=merge['patient_effect']-merge['site_treatment_effect']
merge.sort_values('diff')

```

```python
import os, fnmatch
matches=[]
for root, dirs, files in os.walk('/'):
    if root.startswith('/proc') or root.startswith('/sys') or root.startswith('/dev') or root.startswith('/run'):
        dirs[:] = []
        continue
    for name in files:
        low=name.lower()
        if '71156' in low or '71336' in low or 'ich' in low and 'e9' in low and low.endswith('.pdf'):
            matches.append(os.path.join(root,name))
    if len(matches)>20:
        break
matches[:50], len(matches)

```

```python
import os, re, glob, pathlib, subprocess, json, textwrap, sys, shlex, tempfile, itertools
# use ripgrep for "ICH E9" under /home and /usr/share maybe
for path in ['/home/oai','/usr/share/doc','/mnt/data']:
    try:
        res=subprocess.run(['bash','-lc',f"rg -n 'ICH E9|Statistical Principles for Clinical Trials|Sample Size' {shlex.quote(path)} | head -n 50"],capture_output=True,text=True,timeout=30)
        print('PATH',path)
        print(res.stdout[:5000])
    except Exception as e:
        print(path,e)

```

```python
import requests, os, textwrap, json, re, math, statistics, numpy as np
url='https://www.fda.gov/media/71156/download'
try:
    r=requests.get(url,timeout=20)
    print(r.status_code, r.headers.get('content-type'), len(r.content))
    print(r.text[:200])
except Exception as e:
    print('ERR',e)

```

```python
from pathlib import Path
txt=Path('/home/oai/skills/spreadsheets/API_QUICK_START.md').read_text()
print(txt[:12000])

```

```python
txt=Path('/home/oai/skills/spreadsheets/SKILL.md').read_text()
# print section around "recalculate"
start=txt.find('Verification Rules')
print(txt[start:start+4000])

```

```python
import re, pathlib
txt = Path('/home/oai/skills/spreadsheets/API_QUICK_START.md').read_text()
for m in re.finditer(r'recalculate', txt):
    print(m.start())
    print(txt[m.start()-200:m.start()+500])

```

```python
import artifact_tool, inspect
print(artifact_tool)
print([x for x in dir(artifact_tool) if 'Workbook' in x or 'recalc' in x.lower()][:50])

```

```python
from scipy import stats
def site_effects_table(df):
    rows=[]
    for site in sorted(df['site_id'].unique()):
        sdf=df[df.site_id==site]
        comp=sdf.dropna(subset=['hba1c_change'])
        dx=comp[comp.treatment_arm=='DX24']['hba1c_change']
        pl=comp[comp.treatment_arm=='Placebo']['hba1c_change']
        na=len(dx); nb=len(pl)
        mean_diff=dx.mean()-pl.mean()
        va=dx.var(ddof=1); vb=pl.var(ddof=1)
        se=np.sqrt(va/na + vb/nb)
        dfwelch=(va/na+vb/nb)**2/((va**2)/((na**2)*(na-1)) + (vb**2)/((nb**2)*(nb-1)))
        tcrit=stats.t.ppf(0.975, dfwelch)
        lcl=mean_diff-tcrit*se
        ucl=mean_diff+tcrit*se
        rows.append({
            'site_id':site,
            'treatment_effect':mean_diff,
            'ci_lower':lcl,
            'ci_upper':ucl,
            'patient_count':len(sdf),
            'dropout_count':(sdf['dropout_status']=='Dropout').sum(),
            'analyzed_n':len(comp),
            'dx_mean':dx.mean(),
            'placebo_mean':pl.mean(),
            'dx_n':na,'placebo_n':nb
        })
    out=pd.DataFrame(rows)
    out['high_variance_flag']=out['treatment_effect'].abs()==out['treatment_effect'].abs().max()
    return out
site_effects_full=site_effects_table(trial)
site_effects_full

```

```python
from scipy.stats import norm
alpha=0.05
power=0.90
z_alpha = norm.ppf(1-alpha/2)
z_power = norm.ppf(power)
drop_rate = (trial['dropout_status']=='Dropout').mean()

def sample_size(delta, sigma, alpha=0.05, power=0.90, dropout_rate=drop_rate):
    z_alpha = norm.ppf(1-alpha/2)
    z_power = norm.ppf(power)
    raw = 2 * (z_alpha + z_power)**2 * (sigma**2) / (delta**2)
    infl_unrounded = raw / (1 - dropout_rate)
    infl_rounded = math.ceil(infl_unrounded)
    total = infl_rounded * 2
    return raw, infl_unrounded, infl_rounded, total
import math
for label,res in [('A',full),('B',no_s07)]:
    raw, infl_u, infl_r, total = sample_size(abs(res['effect']), res['pooled_sd'])
    print(label, raw, infl_u, infl_r, total)

```

```python
trial.groupby('dropout_status')[['week24_hba1c','hba1c_change']].apply(lambda g: g.isna().sum())

```

```python
trial['treatment_arm'].value_counts(), trial.groupby('treatment_arm')['dropout_status'].value_counts().unstack(fill_value=0)

```

```python
overall=overall_effect(trial)
eff=overall['effect']; se=overall['se']; df=overall['df']
tcrit=stats.t.ppf(0.975,df)
ci=(eff-tcrit*se, eff+tcrit*se)
overall, ci

```

```python
overall_no_s07=overall_effect(trial[trial.site_id!='S07'])
tcrit=stats.t.ppf(0.975, overall_no_s07['df'])
ci_no_s07=(overall_no_s07['effect']-tcrit*overall_no_s07['se'], overall_no_s07['effect']+tcrit*overall_no_s07['se'])
overall_no_s07, ci_no_s07

```

```python
loso_df['abs_effect']=loso_df['effect'].abs()
loso_df.sort_values('effect').head(), loso_df.sort_values('effect', ascending=False).head(), loso_df.sort_values('p').head(), loso_df.sort_values('p', ascending=False).head()

```

```python
import docx, scipy, PIL
print('docx', docx.__version__)
print('scipy', scipy.__version__)

```

```python
import math, pandas as pd, numpy as np
protocol_target=320
observed_randomized=trial.shape[0]
shortfall=protocol_target-observed_randomized
observed_dropout_rate=(trial['dropout_status']=='Dropout').mean()
site_dropout_rate=(site_log['dropout_n'].sum()/site_log['randomized_n'].sum())
assumed_dropout=0.15
observed_pooled_sd=pooled
assumed_sd=1.1
blank_irb_sites=site_log.loc[site_log['irb_approval_date'].isna(),'site_id'].tolist()
protocol_alpha=float(protocol.loc[protocol.parameter=='extension_significance_level','specified_value'].iloc[0])
protocol_power=float(protocol.loc[protocol.parameter=='power','specified_value'].iloc[0])
summary = {
    'randomized': observed_randomized,
    'protocol_target': protocol_target,
    'shortfall': shortfall,
    'pooled_sd': observed_pooled_sd,
    'assumed_sd': assumed_sd,
    'drop_rate_patient': observed_dropout_rate,
    'drop_rate_site': site_dropout_rate,
    'blank_irb_sites': blank_irb_sites,
    'overall_effect': full['effect'],
    'overall_effect_abs': abs(full['effect']),
}
summary

```

```python
import json, math, pandas as pd, numpy as np
from scipy import stats
# Build all outputs dataframes

# 1 Protocol_vs_Actual
protocol_lookup = protocol.set_index('parameter')['specified_value'].to_dict()

prot_actual_rows = [
    {
        'parameter': 'total_patients_randomized',
        'protocol_parameter': 'total_sample_size_target',
        'protocol_specified_value': int(float(protocol_lookup['total_sample_size_target'])),
        'phase3_trial_data_observed': int(trial.shape[0]),
        'site_enrollment_log_observed': int(site_log['randomized_n'].sum()),
        'reconciled_value_used': int(trial.shape[0]),
        'discrepancy_flag': 1 if trial.shape[0] != int(float(protocol_lookup['total_sample_size_target'])) else 0,
        'notes': f"{int(float(protocol_lookup['total_sample_size_target']))-trial.shape[0]} fewer randomized subjects than protocol target; trial-level and site-log totals match."
    },
    {
        'parameter': 'pooled_sd_hba1c_change',
        'protocol_parameter': 'assumed_sd_pooled',
        'protocol_specified_value': float(protocol_lookup['assumed_sd_pooled']),
        'phase3_trial_data_observed': float(observed_pooled_sd),
        'site_enrollment_log_observed': None,
        'reconciled_value_used': float(observed_pooled_sd),
        'discrepancy_flag': 1 if not np.isclose(observed_pooled_sd, float(protocol_lookup['assumed_sd_pooled'])) else 0,
        'notes': f"Computed from observed Week 24 HbA1c change among completers only (DX24 n={full['n_dx']}, Placebo n={full['n_pl']})."
    },
    {
        'parameter': 'dropout_rate',
        'protocol_parameter': 'assumed_dropout_rate',
        'protocol_specified_value': float(protocol_lookup['assumed_dropout_rate']),
        'phase3_trial_data_observed': float(observed_dropout_rate),
        'site_enrollment_log_observed': float(site_dropout_rate),
        'reconciled_value_used': float(observed_dropout_rate),
        'discrepancy_flag': 1 if not np.isclose(observed_dropout_rate, float(protocol_lookup['assumed_dropout_rate'])) else 0,
        'notes': f"Patient-level dropout count was 70/287; site log summed to 64/287. Patient-level rate used for downstream analyses."
    },
    {
        'parameter': 'irb_approval_documentation',
        'protocol_parameter': 'irb_approval_required',
        'protocol_specified_value': protocol_lookup['irb_approval_required'],
        'phase3_trial_data_observed': None,
        'site_enrollment_log_observed': ", ".join(blank_irb_sites),
        'reconciled_value_used': ", ".join(blank_irb_sites),
        'discrepancy_flag': 1 if len(blank_irb_sites) > 0 else 0,
        'notes': f"Blank IRB approval date fields were present for {len(blank_irb_sites)} sites: {', '.join(blank_irb_sites)}."
    },
]

protocol_vs_actual_df = pd.DataFrame(prot_actual_rows)

# 2 Site_Effects
site_effects_out = site_effects_full[['site_id','treatment_effect','ci_lower','ci_upper','patient_count','dropout_count','high_variance_flag']].copy()
site_effects_out['high_variance_flag'] = site_effects_out['high_variance_flag'].astype(int)

# 3 LeaveOneSiteOut
loso_out = loso_df[['excluded_site_id','N_analyzed','effect','se','p']].copy()
loso_out.columns = ['excluded_site_id','remaining_N','overall_treatment_difference','standard_error','two_sided_p_value']
loso_out = loso_out.sort_values('excluded_site_id').reset_index(drop=True)

# 4 SampleSize_Followup
sample_rows=[]
for scenario, description, res in [
    ('A','Full dataset (all 12 sites)', full),
    ('B',f"Excluding confirmed high-variance site S07", no_s07)
]:
    delta=abs(float(res['effect']))
    sigma=float(res['pooled_sd'])
    raw=2*(z_alpha+z_power)**2*sigma**2/delta**2
    infl_unrounded=raw/(1-observed_dropout_rate)
    infl_rounded=math.ceil(infl_unrounded)
    sample_rows.append({
        'scenario': scenario,
        'dataset_definition': description,
        'effect_size_abs': delta,
        'pooled_sd': sigma,
        'alpha_two_sided': alpha,
        'power': power,
        'dropout_rate_observed': float(observed_dropout_rate),
        'z_alpha_over_2': float(z_alpha),
        'z_power': float(z_power),
        'raw_n_per_arm': raw,
        'inflated_n_per_arm': infl_rounded,
        'total_N': infl_rounded*2,
        'formula': 'n_per_arm = 2*(Z_(1-alpha/2)+Z_power)^2*SD^2/effect_size^2; inflated = ceil(n/(1-dropout_rate))'
    })
sample_df = pd.DataFrame(sample_rows)

# Additional JSON for memo
memo_data = {
    'high_variance_site': 'S07',
    'monitoring_note_site': 'S04',
    'monitoring_conflict': True,
    'overall_effect': float(full['effect']),
    'overall_effect_ci': [float(ci[0]), float(ci[1])],
    'overall_p': float(overall['p']),
    'overall_N_analyzed': int(overall['N_analyzed']),
    'overall_N_randomized': int(overall['N_randomized']),
    'overall_sd': float(full['pooled_sd']),
    'loso_range_effect': [float(loso_out['overall_treatment_difference'].min()), float(loso_out['overall_treatment_difference'].max())],
    'loso_range_p': [float(loso_out['two_sided_p_value'].min()), float(loso_out['two_sided_p_value'].max())],
    'loso_s07': loso_out[loso_out['excluded_site_id']=='S07'].iloc[0].to_dict(),
    'site_effects_table': site_effects_out.to_dict(orient='records'),
    'protocol_vs_actual': protocol_vs_actual_df.to_dict(orient='records'),
    'sample_size': sample_df.to_dict(orient='records'),
    'high_site_effect': site_effects_out[site_effects_out['site_id']=='S07'].iloc[0].to_dict(),
    'monitoring_site_effect': site_effects_out[site_effects_out['site_id']=='S04'].iloc[0].to_dict(),
    'site_log_high_site_effect': float(site_log.loc[site_log.site_id=='S07','site_treatment_effect'].iloc[0]),
    'site_log_s04_effect': float(site_log.loc[site_log.site_id=='S04','site_treatment_effect'].iloc[0]),
    'protocol_sample_size_per_arm': protocol_lookup['calculated_sample_size_per_arm'],
    'protocol_total_target': protocol_lookup['total_sample_size_target'],
    'protocol_mmrm': protocol_lookup['primary_analysis_method'],
    'protocol_missing': protocol_lookup['missing_data_approach'],
}

# Save to /mnt/data for user-visible call
protocol_vs_actual_df.to_csv('/mnt/data/protocol_vs_actual_precomputed.csv', index=False)
site_effects_out.to_csv('/mnt/data/site_effects_precomputed.csv', index=False)
loso_out.to_csv('/mnt/data/loso_precomputed.csv', index=False)
sample_df.to_csv('/mnt/data/sample_size_precomputed.csv', index=False)
with open('/mnt/data/qc_memo_data.json','w') as f:
    json.dump(memo_data,f,indent=2)
print(protocol_vs_actual_df)
print(site_effects_out)
print(loso_out)
print(sample_df)

```

```python
from artifact_tool import Workbook, SpreadsheetFile
print("artifact_tool imported")

```

```python
import os, glob, sys
matches=[]
for root, dirs, files in os.walk('/usr/local/lib/python3.11/site-packages'):
    if 'artifact_tool' in root.lower() or any('artifact_tool' in f.lower() for f in files):
        matches.append(root)
matches[:20], len(matches)

```

```python
import sys, os
print(sys.version)
paths=sys.path
print(paths)

```

```python
matches=[]
for root, dirs, files in os.walk('/opt/pyvenv/lib/python3.13/site-packages'):
    if 'artifact' in root.lower() or any('artifact' in f.lower() for f in files):
        if len(matches)<50:
            matches.append((root, files[:10]))
len(matches), matches[:20]

```

```python
import os
hits=[]
for root, dirs, files in os.walk('/home/oai'):
    for name in files:
        if 'artifact' in name.lower():
            hits.append(os.path.join(root,name))
hits[:100], len(hits)

```

```python
import pkgutil
mods=[m.name for m in pkgutil.iter_modules()]
[x for x in mods if 'spread' in x.lower() or 'excel' in x.lower() or 'workbook' in x.lower() or 'artifact' in x.lower()][:100]

```

```python
import openpyxl
print(openpyxl.__version__)

```

```python
# cross-check hba1c_change = week24 - baseline for nonmissing
diff = trial.dropna(subset=['week24_hba1c']).assign(calc=lambda d:d.week24_hba1c-d.baseline_hba1c)
print((trial.dropna(subset=['week24_hba1c'])['hba1c_change'].round(10) - diff['calc'].round(10)).abs().max())

```

```python
blank_site_counts = site_log.loc[site_log.irb_approval_date.isna(), ['site_id','randomized_n']]
blank_site_counts

```

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Border, Side, Alignment
from openpyxl.worksheet.table import Table, TableStyleInfo
from openpyxl.utils import get_column_letter
from openpyxl.comments import Comment
from openpyxl.formatting.rule import CellIsRule
from openpyxl import load_workbook
import pandas as pd, numpy as np, math, os, json

# Load precomputed data
protocol_vs_actual_df = pd.read_csv('/mnt/data/protocol_vs_actual_precomputed.csv')
site_effects_out = pd.read_csv('/mnt/data/site_effects_precomputed.csv')
loso_out = pd.read_csv('/mnt/data/loso_precomputed.csv')
sample_df = pd.read_csv('/mnt/data/sample_size_precomputed.csv')

# Ensure booleans/flags as ints
site_effects_out['high_variance_flag'] = site_effects_out['high_variance_flag'].astype(int)
protocol_vs_actual_df['discrepancy_flag'] = protocol_vs_actual_df['discrepancy_flag'].astype(int)

# Create workbook
wb = Workbook()
# remove default
default = wb.active
wb.remove(default)

header_fill = PatternFill('solid', fgColor='1F4E78')
subheader_fill = PatternFill('solid', fgColor='D9EAF7')
title_fill = PatternFill('solid', fgColor='DCE6F1')
header_font = Font(color='FFFFFF', bold=True)
bold_font = Font(bold=True)
thin = Side(style='thin', color='B7C9D6')
border = Border(left=thin, right=thin, top=thin, bottom=thin)
center = Alignment(horizontal='center', vertical='center')
center_wrap = Alignment(horizontal='center', vertical='center', wrap_text=True)
left_wrap = Alignment(horizontal='left', vertical='top', wrap_text=True)

def add_dataframe_sheet(wb, name, df, title=None, notes=None):
    ws = wb.create_sheet(title=name)
    start_row = 1
    if title:
        ws.cell(start_row,1,title)
        ws.cell(start_row,1).font = Font(bold=True, size=13, color='1F1F1F')
        ws.cell(start_row,1).fill = title_fill
        ws.cell(start_row,1).alignment = Alignment(horizontal='left', vertical='center')
        ws.merge_cells(start_row=start_row, start_column=1, end_row=start_row, end_column=df.shape[1])
        for col in range(1, df.shape[1]+1):
            ws.cell(start_row,col).border = border
        start_row += 1
    if notes:
        ws.cell(start_row,1,notes)
        ws.cell(start_row,1).alignment = left_wrap
        ws.cell(start_row,1).font = Font(italic=True, size=10, color='555555')
        ws.merge_cells(start_row=start_row, start_column=1, end_row=start_row, end_column=df.shape[1])
        for col in range(1, df.shape[1]+1):
            ws.cell(start_row,col).border = border
        start_row += 1
    # headers
    for j, col in enumerate(df.columns, start=1):
        cell = ws.cell(start_row, j, col)
        cell.fill = header_fill
        cell.font = header_font
        cell.alignment = center_wrap
        cell.border = border
    # data
    for i, row in enumerate(df.itertuples(index=False), start=start_row+1):
        for j, val in enumerate(row, start=1):
            c = ws.cell(i, j, None if pd.isna(val) else val)
            c.border = border
            # align
            if isinstance(val, (int, float, np.integer, np.floating)) and not isinstance(val, bool):
                c.alignment = center
            else:
                c.alignment = left_wrap
    # create table
    end_row = start_row + 1 + len(df) - 1
    end_col = df.shape[1]
    tab = Table(displayName=name.replace(' ','') + 'Table', ref=f"A{start_row}:{get_column_letter(end_col)}{end_row}")
    style = TableStyleInfo(name="TableStyleMedium2", showFirstColumn=False, showLastColumn=False, showRowStripes=True, showColumnStripes=False)
    tab.tableStyleInfo = style
    ws.add_table(tab)
    ws.freeze_panes = ws[f"A{start_row+1}"]
    ws.sheet_view.zoomScale = 90
    return ws, start_row, end_row, end_col

# Sheet 1
protocol_title = "DX24-301 Protocol vs Actual Reconciliation"
protocol_notes = "Patient-level phase3_trial_data.csv was treated as the source of truth when aggregate site_enrollment_log.csv values conflicted."
ws1, hdr1, end1, cols1 = add_dataframe_sheet(wb, 'Protocol_vs_Actual', protocol_vs_actual_df, protocol_title, protocol_notes)

# Format columns/rows for Sheet 1
# Determine row mapping
data_start1 = hdr1 + 1
# Row specific formats: 1 randomized, 2 pooled SD, 3 dropout_rate, 4 IRB text
for row in range(data_start1, end1+1):
    param = ws1.cell(row,1).value
    # flag col
    ws1.cell(row,7).alignment = center
    if ws1.cell(row,7).value == 1:
        for c in range(1, cols1+1):
            if c == 7:
                ws1.cell(row,c).fill = PatternFill('solid', fgColor='F4CCCC')
    if param == 'total_patients_randomized':
        for c in [3,4,5,6]:
            ws1.cell(row,c).number_format = '0'
    elif param == 'pooled_sd_hba1c_change':
        for c in [3,4,6]:
            ws1.cell(row,c).number_format = '0.000'
    elif param == 'dropout_rate':
        for c in [3,4,5,6]:
            ws1.cell(row,c).number_format = '0.0%'
    elif param == 'irb_approval_documentation':
        for c in [3,5,6]:
            ws1.cell(row,c).alignment = left_wrap

# Widths
widths1 = {
    1: 28, 2: 24, 3: 20, 4: 22, 5: 24, 6: 20, 7: 16, 8: 70
}
for col_idx,width in widths1.items():
    ws1.column_dimensions[get_column_letter(col_idx)].width = width

# Sheet 2
site_title = "Per-Site Treatment Effects (DX24 - Placebo)"
site_notes = "Treatment effect and 95% CI were computed from observed Week 24 HbA1c change among subjects with non-missing Week 24 values. Negative values favor DX24."
ws2, hdr2, end2, cols2 = add_dataframe_sheet(wb, 'Site_Effects', site_effects_out, site_title, site_notes)
data_start2 = hdr2 + 1
for row in range(data_start2, end2+1):
    for c in [2,3,4]:
        ws2.cell(row,c).number_format = '0.000'
        ws2.cell(row,c).alignment = center
    for c in [5,6,7]:
        ws2.cell(row,c).number_format = '0'
        ws2.cell(row,c).alignment = center
    if ws2.cell(row,7).value == 1:
        for c in range(1, cols2+1):
            ws2.cell(row,c).fill = PatternFill('solid', fgColor='FFF2CC')
            ws2.cell(row,c).font = Font(bold=True)
widths2 = {1:12, 2:18, 3:14, 4:14, 5:14, 6:14, 7:18}
for c,w in widths2.items():
    ws2.column_dimensions[get_column_letter(c)].width = w

# Sheet 3
loso_title = "Leave-One-Site-Out Sensitivity Analysis"
loso_notes = "remaining_N reflects analyzable subjects with observed Week 24 HbA1c change after the excluded site was removed. Treatment difference is DX24 - Placebo."
ws3, hdr3, end3, cols3 = add_dataframe_sheet(wb, 'LeaveOneSiteOut', loso_out, loso_title, loso_notes)
data_start3 = hdr3 + 1
for row in range(data_start3, end3+1):
    ws3.cell(row,2).number_format = '0'
    for c in [3,4]:
        ws3.cell(row,c).number_format = '0.000'
    ws3.cell(row,5).number_format = '0.00E+00'
    for c in [2,3,4,5]:
        ws3.cell(row,c).alignment = center
    if ws3.cell(row,1).value == 'S07':
        for c in range(1, cols3+1):
            ws3.cell(row,c).fill = PatternFill('solid', fgColor='FFF2CC')
            ws3.cell(row,c).font = Font(bold=True)
widths3 = {1:18, 2:14, 3:26, 4:16, 5:18}
for c,w in widths3.items():
    ws3.column_dimensions[get_column_letter(c)].width = w

# Sheet 4
sample_title = "52-Week Follow-up Sample Size Re-estimation"
sample_notes = "Formula applied per ICH E9 Section 3.5 two-sample parallel-group means approximation: n per arm = 2*(Z_(1-alpha/2)+Z_power)^2*SD^2/effect_size^2; inflated n = ceiling(raw n per arm / (1-dropout rate))."
ws4, hdr4, end4, cols4 = add_dataframe_sheet(wb, 'SampleSize_Followup', sample_df, sample_title, sample_notes)
data_start4 = hdr4 + 1
for row in range(data_start4, end4+1):
    # numeric formats
    for c in [3,4,7,8,10]:
        ws4.cell(row,c).number_format = '0.000'
    for c in [5,6,9]:
        ws4.cell(row,c).number_format = '0.0%'
    for c in [11,12]:
        ws4.cell(row,c).number_format = '0'
    for c in range(3,13):
        ws4.cell(row,c).alignment = center
    ws4.cell(row,2).alignment = left_wrap
    ws4.cell(row,13).alignment = left_wrap
widths4 = {1:10,2:34,3:14,4:12,5:14,6:10,7:14,8:10,9:18,10:14,11:18,12:10,13:55}
for c,w in widths4.items():
    ws4.column_dimensions[get_column_letter(c)].width = w

# Add comments? maybe note on synopsis inconsistency
ws1['A{}'.format(data_start1)].comment = Comment("Protocol synopsis also listed calculated_sample_size_per_arm = 50, which is internally inconsistent with a total target of 320 for a 1:1 two-arm trial. The explicit total target of 320 was used because it was specified in the request.", "OpenAI")

# Save workbook
xlsx_path = '/mnt/data/dx24301_qc_analysis_workbook.xlsx'
wb.save(xlsx_path)
print(xlsx_path, os.path.getsize(xlsx_path))

```

```python
wb2 = load_workbook('/mnt/data/dx24301_qc_analysis_workbook.xlsx')
print(wb2.sheetnames)
for s in wb2.sheetnames:
    ws=wb2[s]
    print(s, ws.max_row, ws.max_column, ws['A1'].value)

```

```python
from docx import Document
from docx.shared import Inches, Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.table import WD_TABLE_ALIGNMENT, WD_CELL_VERTICAL_ALIGNMENT
from docx.oxml import OxmlElement
from docx.oxml.ns import qn
from docx.enum.section import WD_SECTION
from docx.enum.text import WD_BREAK
from docx2txt import process as docx2txt_process
import json, math, os, subprocess, textwrap, glob
from pathlib import Path

with open('/mnt/data/qc_memo_data.json') as f:
    memo_data=json.load(f)

def fmt_num(x, d=3):
    return f"{x:.{d}f}"

def fmt_pct(x, d=1):
    return f"{x*100:.{d}f}%"

def fmt_p(x):
    # scientific with 2 sig figs if very small
    if x < 0.0001:
        return f"{x:.2e}"
    return f"{x:.4f}"

def set_cell_shading(cell, fill):
    tcPr = cell._tc.get_or_add_tcPr()
    shd = OxmlElement('w:shd')
    shd.set(qn('w:fill'), fill)
    tcPr.append(shd)

def set_cell_text(cell, text, bold=False, font_size=10, align='left'):
    cell.text = ""
    p = cell.paragraphs[0]
    if align == 'center':
        p.alignment = WD_ALIGN_PARAGRAPH.CENTER
    elif align == 'right':
        p.alignment = WD_ALIGN_PARAGRAPH.RIGHT
    else:
        p.alignment = WD_ALIGN_PARAGRAPH.LEFT
    r = p.add_run(str(text))
    r.bold = bold
    r.font.size = Pt(font_size)
    r.font.name = 'Calibri'

def style_table(table, header_fill='1F4E78', header_text='FFFFFF', font_size=9.5):
    table.alignment = WD_TABLE_ALIGNMENT.CENTER
    table.style = 'Table Grid'
    for row in table.rows:
        for cell in row.cells:
            cell.vertical_alignment = WD_CELL_VERTICAL_ALIGNMENT.CENTER
            for p in cell.paragraphs:
                for run in p.runs:
                    run.font.name = 'Calibri'
                    run.font.size = Pt(font_size)
    for cell in table.rows[0].cells:
        set_cell_shading(cell, header_fill)
        for p in cell.paragraphs:
            for run in p.runs:
                run.font.color.rgb = RGBColor.from_string(header_text)
                run.bold = True

# Build document
doc = Document()
# margins
section = doc.sections[0]
section.top_margin = Inches(0.7)
section.bottom_margin = Inches(0.7)
section.left_margin = Inches(0.8)
section.right_margin = Inches(0.8)

# default font
styles = doc.styles
styles['Normal'].font.name = 'Calibri'
styles['Normal'].font.size = Pt(10.5)

title = doc.add_paragraph()
title.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = title.add_run("DX24-301 Internal QC Methods Review")
run.bold = True
run.font.size = Pt(15)
subtitle = doc.add_paragraph()
subtitle.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = subtitle.add_run("Draft internal memo: protocol reconciliation, site-effect verification, leave-one-site-out sensitivity, follow-up sample size, and ICH E9 review")
run.italic = True
run.font.size = Pt(10.5)

p = doc.add_paragraph()
p.add_run("Scope. ").bold = True
p.add_run(
    "This draft memo summarizes an internal quality-control review of four supplied source files: "
    "trial_protocol_synopsis.csv, phase3_trial_data.csv, site_enrollment_log.csv, and monitoring_note.pdf. "
    "When aggregate summaries disagreed with patient-level records, the patient-level dataset was used as the reconciled source of truth for downstream analyses."
)

p = doc.add_paragraph()
p.add_run("Analytical basis. ").bold = True
p.add_run(
    "The supplied patient-level dataset contained baseline and Week 24 HbA1c values, a derived change score, treatment arm, site identifier, and dropout status. "
    "Because no repeated post-baseline trajectory data were supplied, the protocol-specified MMRM could not be reconstructed. "
    "For this QC review, treatment differences were therefore estimated as the mean HbA1c change at Week 24 in DX24 minus placebo among subjects with observed Week 24 values; negative values favor DX24. "
    "Per-site 95% confidence intervals and leave-one-site-out p-values were computed with Welch two-sample t methods."
)

# Section 1
doc.add_heading('1. Protocol vs actual reconciliation', level=1)
p = doc.add_paragraph()
p.add_run("Observed enrollment was 287 randomized subjects, which was 33 below the protocol target of 320. ").bold = False
p.add_run(
    "The pooled standard deviation of observed Week 24 HbA1c change was 1.252, exceeding the protocol assumption of 1.1. "
    "Observed dropout from patient-level data was 24.4% (70/287), materially above the protocol assumption of 15.0%. "
    "The aggregate site log reported a different dropout total, 64/287 (22.3%), so the patient-level rate was retained for all subsequent calculations. "
    "IRB approval dates were blank in the site log for Sites S03, S08, and S11."
)

table1 = doc.add_table(rows=1, cols=4)
hdr = table1.rows[0].cells
for i, txt in enumerate(["Metric", "Protocol synopsis", "Observed / reconciled", "QC comment"]):
    set_cell_text(hdr[i], txt, bold=True, font_size=9.5, align='center')
rows_t1 = [
    ("Total randomized", "320", "287", "33 below target; trial_data and site_log totals matched."),
    ("Pooled SD of HbA1c change", "1.1", "1.252", "Calculated from observed Week 24 changes among 217 completers."),
    ("Dropout rate", "15.0%", "24.4% (patient-level); 22.3% in site log", "Patient-level 70/287 used because aggregate log disagreed."),
    ("IRB approval documentation", "Required at all sites", "Blank date fields at S03, S08, S11", "Each flagged site had randomized subjects (24 each)."),
]
for row in rows_t1:
    cells = table1.add_row().cells
    for i, txt in enumerate(row):
        set_cell_text(cells[i], txt, font_size=9.3, align='left' if i in [0,3] else 'center')
style_table(table1, font_size=9.3)

p = doc.add_paragraph()
p.add_run("Additional QC observation. ").bold = True
p.add_run(
    "The protocol synopsis itself contained an internal sample-size inconsistency: calculated_sample_size_per_arm was listed as 50 while total_sample_size_target was listed as 320 for a two-arm 1:1 study. "
    "The explicit total target of 320 was used for the requested protocol-versus-actual comparison, but the synopsis inconsistency remains unresolved in the supplied files."
)

# Section 2
doc.add_heading('2. High-variance site verification', level=1)
p = doc.add_paragraph()
p.add_run(
    "Using patient-level data, Site S07 had the largest absolute mean treatment effect on HbA1c change and was therefore confirmed as the high-variance site for all subsequent analyses. "
)
p.add_run(
    f"Its treatment effect was {fmt_num(memo_data['high_site_effect']['treatment_effect'])} "
    f"(95% CI {fmt_num(memo_data['high_site_effect']['ci_lower'])} to {fmt_num(memo_data['high_site_effect']['ci_upper'])}). "
)
p.add_run(
    "This did not agree with monitoring_note.pdf, which preliminarily named Site S04 from aggregate-only review. "
    f"Patient-level recomputation for S04 produced a smaller effect of {fmt_num(memo_data['monitoring_site_effect']['treatment_effect'])} "
    f"(95% CI {fmt_num(memo_data['monitoring_site_effect']['ci_lower'])} to {fmt_num(memo_data['monitoring_site_effect']['ci_upper'])}). "
    "The site_enrollment_log ranking was directionally consistent with S07 as the most extreme site, although its aggregate effect magnitudes did not exactly reproduce the patient-level estimates."
)

table2 = doc.add_table(rows=1, cols=4)
for i, txt in enumerate(["Site", "Treatment effect", "95% CI", "Interpretation"]):
    set_cell_text(table2.rows[0].cells[i], txt, bold=True, font_size=9.5, align='center')
rows_t2 = [
    ("S07", fmt_num(memo_data['high_site_effect']['treatment_effect']),
     f"{fmt_num(memo_data['high_site_effect']['ci_lower'])} to {fmt_num(memo_data['high_site_effect']['ci_upper'])}",
     "Confirmed high-variance site from patient-level data"),
    ("S04", fmt_num(memo_data['monitoring_site_effect']['treatment_effect']),
     f"{fmt_num(memo_data['monitoring_site_effect']['ci_lower'])} to {fmt_num(memo_data['monitoring_site_effect']['ci_upper'])}",
     "Site named in monitoring_note.pdf; not confirmed"),
]
for row in rows_t2:
    cells = table2.add_row().cells
    set_cell_text(cells[0], row[0], font_size=9.3, align='center')
    set_cell_text(cells[1], row[1], font_size=9.3, align='center')
    set_cell_text(cells[2], row[2], font_size=9.3, align='center')
    set_cell_text(cells[3], row[3], font_size=9.3, align='left')
style_table(table2, font_size=9.3)

p = doc.add_paragraph()
p.add_run(
    "Across all 12 sites, the per-site effect estimates and confidence intervals are provided in the accompanying workbook. "
    "Among the remaining sites, the next largest absolute effects were S05 (-1.513) and S11 (-1.472), both materially smaller in magnitude than S07."
)

# Section 3
doc.add_heading('3. Leave-one-site-out sensitivity analysis', level=1)
p = doc.add_paragraph()
p.add_run(
    f"In the full analyzable dataset, the overall treatment difference was {fmt_num(memo_data['overall_effect'])} "
    f"(95% CI {fmt_num(memo_data['overall_effect_ci'][0])} to {fmt_num(memo_data['overall_effect_ci'][1])}; "
    f"p = {fmt_p(memo_data['overall_p'])}; analyzed N = {memo_data['overall_N_analyzed']}). "
)
p.add_run(
    f"Across the 12 leave-one-site-out scenarios, treatment differences ranged from {fmt_num(memo_data['loso_range_effect'][0])} "
    f"to {fmt_num(memo_data['loso_range_effect'][1])}, and two-sided p-values ranged from {fmt_p(memo_data['loso_range_p'][0])} "
    f"to {fmt_p(memo_data['loso_range_p'][1])}. "
    "All 12 exclusion scenarios remained statistically significant at alpha = 0.05."
)
loso_s07 = memo_data['loso_s07']
p = doc.add_paragraph()
p.add_run("Key exclusion result. ").bold = True
p.add_run(
    f"When the confirmed high-variance site S07 was excluded, significance was maintained "
    f"(remaining N = {int(loso_s07['remaining_N'])}, treatment difference = {fmt_num(loso_s07['overall_treatment_difference'])}, "
    f"SE = {fmt_num(loso_s07['standard_error'])}, p = {fmt_p(loso_s07['two_sided_p_value'])}). "
    "This was the exclusion scenario that attenuated the treatment effect the most, but it did not reverse or nullify the primary conclusion."
)

# Section 4
doc.add_heading('4. Planned 52-week follow-up sample size re-estimation', level=1)
p = doc.add_paragraph()
p.add_run(
    "Sample size was re-estimated with the two-sample parallel-group means approximation referenced to ICH E9 Section 3.5: "
    "n per arm = 2*(Z_(1-alpha/2) + Z_power)^2*SD^2 / effect_size^2. "
    "The observed dropout rate from patient-level data, 24.4%, was then used for inflation in both scenarios. "
    "The absolute treatment difference was used as effect size, with alpha = 0.05 two-sided and power = 90% from the protocol synopsis."
)

table3 = doc.add_table(rows=1, cols=7)
for i, txt in enumerate(["Scenario", "Dataset", "Effect size", "SD", "Dropout", "Raw n/arm", "Inflated total N"]):
    set_cell_text(table3.rows[0].cells[i], txt, bold=True, font_size=9.3, align='center')
for row in memo_data['sample_size']:
    cells = table3.add_row().cells
    scenario = row['scenario']
    dataset = "All 12 sites" if scenario == 'A' else "Excluding S07"
    set_cell_text(cells[0], scenario, font_size=9.1, align='center')
    set_cell_text(cells[1], dataset, font_size=9.1, align='center')
    set_cell_text(cells[2], fmt_num(row['effect_size_abs']), font_size=9.1, align='center')
    set_cell_text(cells[3], fmt_num(row['pooled_sd']), font_size=9.1, align='center')
    set_cell_text(cells[4], fmt_pct(row['dropout_rate_observed']), font_size=9.1, align='center')
    set_cell_text(cells[5], f"{row['raw_n_per_arm']:.2f}", font_size=9.1, align='center')
    set_cell_text(cells[6], f"{int(row['total_N'])} ({int(row['inflated_n_per_arm'])}/arm)", font_size=9.1, align='center')
style_table(table3, font_size=9.1)

p = doc.add_paragraph()
p.add_run(
    "Scenario A, using all sites, yielded a raw requirement of 26.21 subjects per arm and an inflated requirement of 35 per arm (total N = 70). "
    "Scenario B, excluding S07, yielded a raw requirement of 33.25 subjects per arm and an inflated requirement of 44 per arm (total N = 88). "
    "The larger Scenario B requirement was driven primarily by the smaller observed effect size after removal of S07; the pooled SD decreased only modestly."
)

# Section 5
doc.add_heading('5. ICH E9 review and deviations', level=1)
p = doc.add_paragraph()
p.add_run(
    "The analytical decisions used in this QC review were assessed against ICH E9 sections specifically relevant to prespecification, analysis sets, missing data, subgroup interpretation, and sample size."
)

table4 = doc.add_table(rows=1, cols=3)
for i, txt in enumerate(["Analytical decision", "ICH E9 section(s)", "QC assessment"]):
    set_cell_text(table4.rows[0].cells[i], txt, bold=True, font_size=9.3, align='center')
rows_t4 = [
    (
        "Leave-one-site-out sensitivity design",
        "Section 5.1 (Prespecification of the Analysis); Section 5.7 (Subgroups, Interactions and Covariates)",
        "Appropriate as a supportive sensitivity exercise, but post hoc relative to the protocol synopsis and therefore exploratory rather than confirmatory."
    ),
    (
        "Site-level high-variance identification",
        "Section 5.7 (Subgroups, Interactions and Covariates)",
        "Acceptable for descriptive center-level screening. No multiplicity adjustment was applied, so the site ranking should not be interpreted as a confirmatory subgroup finding."
    ),
    (
        "Missing data handling",
        "Section 5.2.1 (Full Analysis Set); Section 5.3 (Missing Values and Outliers)",
        "Deviation flagged. The synopsis specified MMRM under an MAR assumption, but the supplied dataset did not contain repeated measurements needed to reproduce that model. Observed-case complete-case analyses were used instead, so these results should not replace the final protocol-specified analysis."
    ),
    (
        "Follow-up sample size re-estimation",
        "Section 3.5 (Sample Size)",
        "Aligned with the requested two-sample formula and protocol alpha/power inputs. Dropout inflation was based on reconciled observed data, which is acceptable for planning but should be revisited if 52-week attrition is expected to differ from 24-week attrition."
    ),
]
for row in rows_t4:
    cells = table4.add_row().cells
    set_cell_text(cells[0], row[0], font_size=9.0, align='left')
    set_cell_text(cells[1], row[1], font_size=9.0, align='center')
    set_cell_text(cells[2], row[2], font_size=9.0, align='left')
style_table(table4, font_size=9.0)

p = doc.add_paragraph()
p.add_run("Overall interpretation. ").bold = True
p.add_run(
    "The reconciled patient-level data support a robust DX24 treatment effect at Week 24 that is not wholly dependent on one site, although Site S07 clearly exerts the largest single-site influence. "
    "The main methodological limitation is that only observed-case Week 24 data were available, so the protocol-specified MMRM and MAR-based handling of missingness could not be reproduced in this QC package."
)

p = doc.add_paragraph()
p.add_run("Conclusion. ").bold = True
p.add_run(
    "For internal filing purposes, the principal reconciled findings are: 287 randomized subjects versus a target of 320; observed pooled SD 1.252 versus protocol assumption 1.1; observed dropout 24.4% versus protocol assumption 15.0%; blank IRB approval dates at S03, S08, and S11; and confirmation of S07, not S04, as the high-variance site from patient-level data. "
    "All leave-one-site-out analyses remained statistically significant, including exclusion of S07. "
    "The planned 52-week follow-up study would require approximately 70 total subjects under the full-dataset scenario and 88 total subjects after excluding S07, using the requested ICH E9 Section 3.5 formula and observed dropout inflation."
)

# Save docx
docx_path = '/mnt/data/dx24301_internal_methods_memo.docx'
doc.save(docx_path)
print(docx_path, os.path.getsize(docx_path))

```

```python
import subprocess, os, textwrap, glob, json, pathlib, shutil, sys, tempfile, PIL.Image as Image
out_dir='/mnt/data/_memo_render'
if os.path.exists(out_dir):
    shutil.rmtree(out_dir)
os.makedirs(out_dir, exist_ok=True)
cmd=['python','/home/oai/skills/docx/render_docx.py',docx_path,'--output_dir',out_dir]
res=subprocess.run(cmd,capture_output=True,text=True,timeout=300)
print('returncode',res.returncode)
print(res.stdout[:2000])
print(res.stderr[:4000])
print(glob.glob(out_dir+'/*')[:20])

```

```python
from PIL import Image, ImageOps, ImageDraw
import matplotlib.pyplot as plt, glob, os, math
imgs=[Image.open(p) for p in sorted(glob.glob('/mnt/data/_memo_render/page-*.png'))]
[(img.size) for img in imgs]

```

```python
import matplotlib.pyplot as plt, math
fig, axes = plt.subplots(len(imgs), 1, figsize=(12, 24))
for ax, img, p in zip(axes, imgs, sorted(glob.glob('/mnt/data/_memo_render/page-*.png'))):
    ax.imshow(img)
    ax.set_title(os.path.basename(p))
    ax.axis('off')
plt.tight_layout()
plt.show()

```

```python
# show page 3 larger
img=imgs[2]
plt.figure(figsize=(14,18))
plt.imshow(img)
plt.axis('off')
plt.show()

```

```python
for idx in [0,1]:
    plt.figure(figsize=(14,18))
    plt.imshow(imgs[idx])
    plt.axis('off')
    plt.show()

```

```python
import shutil, subprocess, glob, os, textwrap, json, sys, tempfile, pathlib
soffice = shutil.which('soffice') or shutil.which('libreoffice')
print('soffice',soffice)

```

```python
import os, shutil, subprocess, glob, pathlib, textwrap
outdir='/mnt/data/_xlsx_pdf'
if os.path.exists(outdir): shutil.rmtree(outdir)
os.makedirs(outdir,exist_ok=True)
cmd=['soffice','--headless','--convert-to','pdf','--outdir',outdir,'/mnt/data/dx24301_qc_analysis_workbook.xlsx']
res=subprocess.run(cmd,capture_output=True,text=True,timeout=300)
print('rc',res.returncode)
print('stdout',res.stdout)
print('stderr',res.stderr)
print(glob.glob(outdir+'/*'))

```

```python
import subprocess, shutil, os, glob
render_dir='/mnt/data/_xlsx_render'
if os.path.exists(render_dir): shutil.rmtree(render_dir)
os.makedirs(render_dir,exist_ok=True)
cmd=['python','/home/oai/skills/pdfs/scripts/render_pdf.py','/mnt/data/_xlsx_pdf/dx24301_qc_analysis_workbook.pdf','--out_dir',render_dir,'--dpi','180']
res=subprocess.run(cmd,capture_output=True,text=True,timeout=300)
print(res.returncode)
print(res.stdout[:1000])
print(res.stderr[:2000])
print(glob.glob(render_dir+'/*')[:10])

```

```python
from PIL import Image
imgs_wb=[Image.open(p) for p in sorted(glob.glob('/mnt/data/_xlsx_render/page-*.png'))]
len(imgs_wb), imgs_wb[0].size

```

```python
import math, os, glob
fig, axes = plt.subplots(math.ceil(len(imgs_wb)/2), 2, figsize=(16, 40))
axes=axes.flatten()
for ax,img,p in zip(axes, imgs_wb, sorted(glob.glob('/mnt/data/_xlsx_render/page-*.png'))):
    ax.imshow(img)
    ax.set_title(os.path.basename(p))
    ax.axis('off')
for ax in axes[len(imgs_wb):]:
    ax.axis('off')
plt.tight_layout()
plt.show()

```

```python
for i in range(4):
    plt.figure(figsize=(14,18))
    plt.imshow(imgs_wb[i])
    plt.title(f'page {i+1}')
    plt.axis('off')
    plt.show()

```

```python
import os, shutil, glob
for path in [
    '/mnt/data/_memo_render',
    '/mnt/data/_xlsx_pdf',
    '/mnt/data/_xlsx_render',
    '/mnt/data/protocol_vs_actual_precomputed.csv',
    '/mnt/data/site_effects_precomputed.csv',
    '/mnt/data/loso_precomputed.csv',
    '/mnt/data/sample_size_precomputed.csv',
    '/mnt/data/qc_memo_data.json',
]:
    if os.path.isdir(path):
        shutil.rmtree(path)
    elif os.path.exists(path):
        os.remove(path)
print('remaining finals', [p for p in glob.glob('/mnt/data/dx24301_*')])

```

```python
import os
for p in ['/mnt/data/dx24301_qc_analysis_workbook.xlsx','/mnt/data/dx24301_internal_methods_memo.docx']:
    print(p, os.path.getsize(p))

```

Done — both files are ready:

- [dx24301_qc_analysis_workbook.xlsx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/cMSg7qmBFJkTKDf)
- [dx24301_internal_methods_memo.docx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/qTuFydnlH5tC4Ga)

Key reconciled findings used in both deliverables:
- Confirmed high-variance site from patient-level data: **S07**
- Monitoring note site **S04** was **not** confirmed
- Excluding **S07** still preserved significance: **p = 5.79e-08**
- Follow-up sample size estimates:
  - **Scenario A:** total **N = 70**
  - **Scenario B (excluding S07):** total **N = 88**
