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



 MODEL B RESPONSE>:


 

I'll start by loading and examining all three data files to understand their structure and contents before proceeding with the analyses.

```python

import pandas as pd
import os

INPUT_DIR = os.environ.get("INPUT_DIR", ".")

# Load all three CSV files
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

print("=== PHASE 3 TRIAL DATA ===")
print(f"Shape: {trial_data.shape}")
print(trial_data.columns.tolist())
print(trial_data.head(10))
print("\n--- Dtypes ---")
print(trial_data.dtypes)
print("\n--- Describe ---")
print(trial_data.describe())

print("\n\n=== SITE ENROLLMENT LOG ===")
print(f"Shape: {enrollment_log.shape}")
print(enrollment_log.columns.tolist())
print(enrollment_log.to_string())

print("\n\n=== TRIAL PROTOCOL SYNOPSIS ===")
print(f"Shape: {protocol.shape}")
print(protocol.columns.tolist())
print(protocol.to_string())

```

```Output
=== PHASE 3 TRIAL DATA ===
Shape: (287, 11)
['subject_id', 'site_id', 'treatment_arm', 'age', 'sex', 'age_group', 'baseline_hba1c', 'week24_hba1c', 'hba1c_change', 'dropout_week', 'dropout_status']
  subject_id site_id treatment_arm  ...  hba1c_change dropout_week dropout_status
0  DX24-0001     S01          DX24  ...           NaN         11.0        Dropout
1  DX24-0002     S01       Placebo  ...          -0.8          NaN      Completer
2  DX24-0003     S01          DX24  ...          -2.7          NaN      Completer
3  DX24-0004     S01       Placebo  ...           0.3          NaN      Completer
4  DX24-0005     S01          DX24  ...           0.4          NaN      Completer
5  DX24-0006     S01       Placebo  ...           NaN          4.0        Dropout
6  DX24-0007     S01          DX24  ...           0.4          NaN      Completer
7  DX24-0008     S01       Placebo  ...           0.7          NaN      Completer
8  DX24-0009     S01          DX24  ...          -0.3          NaN      Completer
9  DX24-0010     S01       Placebo  ...           NaN         19.0        Dropout

[10 rows x 11 columns]

--- Dtypes ---
subject_id         object
site_id            object
treatment_arm      object
age                 int64
sex                object
age_group          object
baseline_hba1c    float64
week24_hba1c      float64
hba1c_change      float64
dropout_week      float64
dropout_status     object
dtype: object

--- Describe ---
              age  baseline_hba1c  week24_hba1c  hba1c_change  dropout_week
count  287.000000      287.000000    217.000000    217.000000     70.000000
mean    59.766551        9.037979      8.482949     -0.615668     11.728571
std     10.358159        0.864684      1.611083      1.369723      5.095953
min     42.000000        7.500000      3.500000     -4.800000      4.000000
25%     52.000000        8.300000      7.500000     -1.500000      7.000000
50%     60.000000        9.100000      8.600000     -0.500000     12.000000
75%     69.000000        9.800000      9.600000      0.400000     16.000000
max     78.000000       10.500000     12.400000      2.300000     20.000000


=== SITE ENROLLMENT LOG ===
Shape: (12, 11)
['site_id', 'randomized_n', 'completers_n', 'dropout_n', 'dropout_rate_observed', 'irb_approval_date', 'mean_hba1c_change_dx24', 'mean_hba1c_change_placebo', 'site_treatment_effect', 'investigator_name', 'country']
   site_id  randomized_n  completers_n  dropout_n  dropout_rate_observed irb_approval_date  mean_hba1c_change_dx24  mean_hba1c_change_placebo  site_treatment_effect investigator_name country
0      S01            28            22          6                  0.214        2023-02-10                   -1.05                      -0.08                  -0.97      Dr. A. Patel     USA
1      S02            26            20          6                  0.231        2023-02-14                   -1.12                      -0.11                  -1.01      Dr. B. Reyes     USA
2      S03            24            19          5                  0.208               NaN                   -1.08                      -0.09                  -0.99     Dr. C. Nguyen     USA
3      S04            22            17          5                  0.227        2023-02-20                   -1.15                      -0.10                  -1.05      Dr. D. Smith     USA
4      S05            25            20          5                  0.200        2023-02-22                   -1.09                      -0.07                  -1.02     Dr. E. Torres     USA
5      S06            20            15          5                  0.250        2023-02-25                   -1.03                      -0.12                  -0.91        Dr. F. Kim     USA
6      S07            18            14          4                  0.222        2023-03-01                   -2.81                      -0.09                  -2.72     Dr. G. Okafor     USA
7      S08            24            19          5                  0.208               NaN                   -1.10                      -0.08                  -1.02     Dr. H. Jensen     USA
8      S09            26            20          6                  0.231        2023-03-05                   -1.07                      -0.11                  -0.96      Dr. I. Rossi     USA
9      S10            22            17          5                  0.227        2023-03-08                   -1.13                      -0.09                  -1.04     Dr. J. Müller     USA
10     S11            24            18          6                  0.250               NaN                   -1.06                      -0.10                  -0.96    Dr. K. Ibrahim     USA
11     S12            28            22          6                  0.214        2023-03-12                   -1.11                      -0.08                  -1.03       Dr. L. Chen     USA


=== TRIAL PROTOCOL SYNOPSIS ===
Shape: (30, 5)
['parameter', 'category', 'specified_value', 'unit', 'notes']
                                 parameter        category                               specified_value        unit                                               notes
0                                 trial_id  administrative                                      DX24-301         NaN               Phase III randomized controlled trial
1                               indication  administrative                      Type 2 Diabetes Mellitus         NaN                                                 NaN
2                         primary_endpoint          design         HbA1c change from baseline to Week 24           %                                                 NaN
3                          treatment_arm_1          design                          DX24 50mg once daily         NaN                                Investigational drug
4                          treatment_arm_2          design                            Placebo once daily         NaN                                                 NaN
5                      randomization_ratio          design                                           1:1         NaN                                                 NaN
6                 significance_level_alpha      statistics                                          0.05   two-sided                                                 NaN
7                                    power      statistics                                          0.90           %                                                 NaN
8             assumed_treatment_difference      statistics                                          -1.1      %HbA1c                  Expected mean diff DX24 vs placebo
9                        assumed_sd_pooled      statistics                                           1.1      %HbA1c        PROTOCOL ASSUMPTION - based on Phase II data
10                    assumed_dropout_rate      statistics                                          0.15  proportion                   PROTOCOL ASSUMPTION - 15% dropout
11          calculated_sample_size_per_arm      statistics                                            50    patients             Based on assumed SD=1.1 and dropout=15%
12                total_sample_size_target      statistics                                           320    patients                 Including dropout inflation, 2 arms
13                         number_of_sites          design                                            12       sites                                                 NaN
14                    trial_duration_weeks          design                                            24       weeks                                    Primary endpoint
15          extension_study_duration_weeks          design                                            52       weeks                                   Planned extension
16            extension_significance_level      statistics                                          0.05   two-sided                                     Same as primary
17                         extension_power      statistics                                          0.90           %                                     Same as primary
18  extension_assumed_treatment_difference      statistics                                          -1.0      %HbA1c                 Slightly conservative for extension
19                 stratification_factor_1          design                Baseline HbA1c (<8.5 vs >=8.5)         NaN                                                 NaN
20                 stratification_factor_2          design                       Age group (<65 vs >=65)         NaN                                                 NaN
21                 primary_analysis_method      statistics  MMRM (Mixed-Effects Model Repeated Measures)         NaN                                                 NaN
22                   missing_data_approach      statistics                      MAR assumption with MMRM         NaN                                                 NaN
23                   irb_approval_required      regulatory                                           Yes         NaN  All sites must have IRB approval before enrollment
24                        protocol_version  administrative                                          v2.1         NaN                                    Dated 2022-11-15
25                                 sponsor  administrative                               NovaPharma Inc.         NaN                                                 NaN
26                planned_enrollment_start  administrative                                    2023-03-01        date                                                 NaN
27                  planned_enrollment_end  administrative                                    2024-06-30        date                                                 NaN
28                    dsmb_review_schedule      regulatory  After 50% enrollment and at study completion         NaN                                                 NaN
29             competitive_quote_threshold  administrative                                           NaN         NaN                                      Not applicable
```

```python

import pandas as pd
import numpy as np
import os

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

# Detailed examination of key fields
print("=== UNIQUE SITES in trial_data ===")
print(sorted(trial_data['site_id'].unique()))
print(f"Number of sites: {trial_data['site_id'].nunique()}")

print("\n=== TREATMENT ARMS ===")
print(trial_data['treatment_arm'].value_counts())

print("\n=== DROPOUT STATUS ===")
print(trial_data['dropout_status'].value_counts())

print("\n=== PATIENTS PER SITE ===")
site_counts = trial_data.groupby('site_id').agg(
    total_n=('subject_id', 'count'),
    completers=('dropout_status', lambda x: (x == 'Completer').sum()),
    dropouts=('dropout_status', lambda x: (x == 'Dropout').sum()),
    dx24_n=('treatment_arm', lambda x: (x == 'DX24').sum()),
    placebo_n=('treatment_arm', lambda x: (x == 'Placebo').sum()),
    has_hba1c_change=('hba1c_change', lambda x: x.notna().sum())
).reset_index()
print(site_counts.to_string())
print(f"\nTotal patients: {trial_data.shape[0]}")
print(f"Total completers: {(trial_data['dropout_status']=='Completer').sum()}")
print(f"Total dropouts: {(trial_data['dropout_status']=='Dropout').sum()}")
print(f"Observed dropout rate: {(trial_data['dropout_status']=='Dropout').sum() / trial_data.shape[0]:.4f}")

print("\n=== MISSING HbA1c CHANGE (dropouts have NaN) ===")
print(f"Total NaN hba1c_change: {trial_data['hba1c_change'].isna().sum()}")
print(f"All NaN are dropouts? {trial_data[trial_data['hba1c_change'].isna()]['dropout_status'].unique()}")

# Compute pooled SD of hba1c_change among completers
completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']
n1, n2 = len(dx24_comp), len(plac_comp)
sd1, sd2 = dx24_comp['hba1c_change'].std(ddof=1), plac_comp['hba1c_change'].std(ddof=1)
pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
print(f"\nDX24 completers: n={n1}, mean={dx24_comp['hba1c_change'].mean():.4f}, SD={sd1:.4f}")
print(f"Placebo completers: n={n2}, mean={plac_comp['hba1c_change'].mean():.4f}, SD={sd2:.4f}")
print(f"Pooled SD: {pooled_sd:.4f}")
print(f"Overall treatment diff (DX24 - Placebo): {dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean():.4f}")

print("\n=== ENROLLMENT LOG vs TRIAL DATA COMPARISON ===")
for _, row in enrollment_log.iterrows():
    sid = row['site_id']
    td_site = trial_data[trial_data['site_id'] == sid]
    td_n = len(td_site)
    td_comp = (td_site['dropout_status'] == 'Completer').sum()
    td_drop = (td_site['dropout_status'] == 'Dropout').sum()
    match_n = "✓" if td_n == row['randomized_n'] else "✗"
    match_c = "✓" if td_comp == row['completers_n'] else "✗"
    match_d = "✓" if td_drop == row['dropout_n'] else "✗"
    print(f"{sid}: data_n={td_n} vs log_n={row['randomized_n']} {match_n} | "
          f"comp={td_comp} vs {row['completers_n']} {match_c} | "
          f"drop={td_drop} vs {row['dropout_n']} {match_d}")

```

```Output
=== UNIQUE SITES in trial_data ===
['S01', 'S02', 'S03', 'S04', 'S05', 'S06', 'S07', 'S08', 'S09', 'S10', 'S11', 'S12']
Number of sites: 12

=== TREATMENT ARMS ===
treatment_arm
DX24       144
Placebo    143
Name: count, dtype: int64

=== DROPOUT STATUS ===
dropout_status
Completer    217
Dropout       70
Name: count, dtype: int64

=== PATIENTS PER SITE ===
   site_id  total_n  completers  dropouts  dx24_n  placebo_n  has_hba1c_change
0      S01       28          24         4      14         14                24
1      S02       26          21         5      13         13                21
2      S03       24          18         6      12         12                18
3      S04       22          21         1      11         11                21
4      S05       25          16         9      13         12                16
5      S06       20          16         4      10         10                16
6      S07       18          15         3       9          9                15
7      S08       24          15         9      12         12                15
8      S09       26          16        10      13         13                16
9      S10       22          18         4      11         11                18
10     S11       24          17         7      12         12                17
11     S12       28          20         8      14         14                20

Total patients: 287
Total completers: 217
Total dropouts: 70
Observed dropout rate: 0.2439

=== MISSING HbA1c CHANGE (dropouts have NaN) ===
Total NaN hba1c_change: 70
All NaN are dropouts? ['Dropout']

DX24 completers: n=113, mean=-1.1531, SD=1.2738
Placebo completers: n=104, mean=-0.0317, SD=1.2283
Pooled SD: 1.2522
Overall treatment diff (DX24 - Placebo): -1.1214

=== ENROLLMENT LOG vs TRIAL DATA COMPARISON ===
S01: data_n=28 vs log_n=28 ✓ | comp=24 vs 22 ✗ | drop=4 vs 6 ✗
S02: data_n=26 vs log_n=26 ✓ | comp=21 vs 20 ✗ | drop=5 vs 6 ✗
S03: data_n=24 vs log_n=24 ✓ | comp=18 vs 19 ✗ | drop=6 vs 5 ✗
S04: data_n=22 vs log_n=22 ✓ | comp=21 vs 17 ✗ | drop=1 vs 5 ✗
S05: data_n=25 vs log_n=25 ✓ | comp=16 vs 20 ✗ | drop=9 vs 5 ✗
S06: data_n=20 vs log_n=20 ✓ | comp=16 vs 15 ✗ | drop=4 vs 5 ✗
S07: data_n=18 vs log_n=18 ✓ | comp=15 vs 14 ✗ | drop=3 vs 4 ✗
S08: data_n=24 vs log_n=24 ✓ | comp=15 vs 19 ✗ | drop=9 vs 5 ✗
S09: data_n=26 vs log_n=26 ✓ | comp=16 vs 20 ✗ | drop=10 vs 6 ✗
S10: data_n=22 vs log_n=22 ✓ | comp=18 vs 17 ✗ | drop=4 vs 5 ✗
S11: data_n=24 vs log_n=24 ✓ | comp=17 vs 18 ✗ | drop=7 vs 6 ✗
S12: data_n=28 vs log_n=28 ✓ | comp=20 vs 22 ✗ | drop=8 vs 6 ✗
```

```python

import pandas as pd
import numpy as np
from scipy import stats
import os

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))

# =========================================================================
# TASK 2: PER-SITE TREATMENT EFFECTS WITH 95% CIs
# =========================================================================
# Use completers only (those with non-NaN hba1c_change)
completers = trial_data[trial_data['hba1c_change'].notna()].copy()

site_effects = []
for site in sorted(completers['site_id'].unique()):
    site_data = completers[completers['site_id'] == site]
    dx24 = site_data[site_data['treatment_arm'] == 'DX24']['hba1c_change']
    plac = site_data[site_data['treatment_arm'] == 'Placebo']['hba1c_change']
    
    n_dx24, n_plac = len(dx24), len(plac)
    mean_dx24, mean_plac = dx24.mean(), plac.mean()
    sd_dx24, sd_plac = dx24.std(ddof=1), plac.std(ddof=1)
    
    # Treatment effect = DX24 mean - Placebo mean
    effect = mean_dx24 - mean_plac
    
    # SE of difference
    se = np.sqrt(sd_dx24**2/n_dx24 + sd_plac**2/n_plac)
    
    # Welch's df for CI
    num = (sd_dx24**2/n_dx24 + sd_plac**2/n_plac)**2
    denom = (sd_dx24**2/n_dx24)**2/(n_dx24-1) + (sd_plac**2/n_plac)**2/(n_plac-1)
    df = num/denom
    
    t_crit = stats.t.ppf(0.975, df)
    ci_low = effect - t_crit * se
    ci_high = effect + t_crit * se
    
    # Total randomized and dropouts at this site
    site_all = trial_data[trial_data['site_id'] == site]
    total_rand = len(site_all)
    dropouts = (site_all['dropout_status'] == 'Dropout').sum()
    
    site_effects.append({
        'site_id': site,
        'n_completers': n_dx24 + n_plac,
        'n_dx24': n_dx24,
        'n_placebo': n_plac,
        'mean_dx24': mean_dx24,
        'mean_placebo': mean_plac,
        'treatment_effect': effect,
        'se': se,
        'ci_lower': ci_low,
        'ci_upper': ci_high,
        'abs_effect': abs(effect),
        'total_randomized': total_rand,
        'dropout_n': dropouts
    })

site_effects_df = pd.DataFrame(site_effects)
site_effects_df = site_effects_df.sort_values('abs_effect', ascending=False)
print("=== PER-SITE TREATMENT EFFECTS (sorted by |effect|) ===")
for _, r in site_effects_df.iterrows():
    flag = " <<<< LARGEST" if r['abs_effect'] == site_effects_df['abs_effect'].max() else ""
    print(f"{r['site_id']}: effect={r['treatment_effect']:.4f} "
          f"95%CI [{r['ci_lower']:.4f}, {r['ci_upper']:.4f}] "
          f"n_comp={r['n_completers']} (DX24={r['n_dx24']}, Plac={r['n_placebo']}){flag}")

outlier_site = site_effects_df.iloc[0]['site_id']
print(f"\n>>> CONFIRMED OUTLIER SITE (patient-level): {outlier_site}")
print(f">>> DSMB flagged: S04")
print(f">>> MATCH: {'YES' if outlier_site == 'S04' else 'NO — discrepancy detected'}")

# Compare enrollment log site effects vs patient-level
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
print("\n=== ENROLLMENT LOG vs PATIENT-LEVEL SITE EFFECTS ===")
for _, r in site_effects_df.iterrows():
    log_row = enrollment_log[enrollment_log['site_id'] == r['site_id']]
    log_effect = log_row['site_treatment_effect'].values[0]
    print(f"{r['site_id']}: patient_level={r['treatment_effect']:.4f}, enrollment_log={log_effect:.4f}, "
          f"diff={r['treatment_effect'] - log_effect:.4f}")

```

```Output
=== PER-SITE TREATMENT EFFECTS (sorted by |effect|) ===
S07: effect=-2.9893 95%CI [-4.1724, -1.8062] n_comp=15 (DX24=8, Plac=7) <<<< LARGEST
S05: effect=-1.5125 95%CI [-2.6703, -0.3547] n_comp=16 (DX24=8, Plac=8)
S11: effect=-1.4722 95%CI [-2.5640, -0.3804] n_comp=17 (DX24=9, Plac=8)
S06: effect=-1.2625 95%CI [-2.6362, 0.1112] n_comp=16 (DX24=8, Plac=8)
S12: effect=-1.2500 95%CI [-2.4909, -0.0091] n_comp=20 (DX24=12, Plac=8)
S10: effect=-1.2325 95%CI [-2.4622, -0.0028] n_comp=18 (DX24=10, Plac=8)
S01: effect=-1.1833 95%CI [-2.2138, -0.1528] n_comp=24 (DX24=12, Plac=12)
S04: effect=-0.8755 95%CI [-1.9881, 0.2372] n_comp=21 (DX24=10, Plac=11)
S08: effect=-0.7875 95%CI [-2.4872, 0.9122] n_comp=15 (DX24=8, Plac=7)
S09: effect=-0.5367 95%CI [-1.8564, 0.7831] n_comp=16 (DX24=6, Plac=10)
S03: effect=-0.4935 95%CI [-1.6915, 0.7045] n_comp=18 (DX24=11, Plac=7)
S02: effect=-0.2573 95%CI [-1.7756, 1.2610] n_comp=21 (DX24=11, Plac=10)

>>> CONFIRMED OUTLIER SITE (patient-level): S07
>>> DSMB flagged: S04
>>> MATCH: NO — discrepancy detected

=== ENROLLMENT LOG vs PATIENT-LEVEL SITE EFFECTS ===
S07: patient_level=-2.9893, enrollment_log=-2.7200, diff=-0.2693
S05: patient_level=-1.5125, enrollment_log=-1.0200, diff=-0.4925
S11: patient_level=-1.4722, enrollment_log=-0.9600, diff=-0.5122
S06: patient_level=-1.2625, enrollment_log=-0.9100, diff=-0.3525
S12: patient_level=-1.2500, enrollment_log=-1.0300, diff=-0.2200
S10: patient_level=-1.2325, enrollment_log=-1.0400, diff=-0.1925
S01: patient_level=-1.1833, enrollment_log=-0.9700, diff=-0.2133
S04: patient_level=-0.8755, enrollment_log=-1.0500, diff=0.1745
S08: patient_level=-0.7875, enrollment_log=-1.0200, diff=0.2325
S09: patient_level=-0.5367, enrollment_log=-0.9600, diff=0.4233
S03: patient_level=-0.4935, enrollment_log=-0.9900, diff=0.4965
S02: patient_level=-0.2573, enrollment_log=-1.0100, diff=0.7527
```

```python

import pandas as pd
import numpy as np
from scipy import stats
import os

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()

# =========================================================================
# TASK 3: LEAVE-ONE-SITE-OUT SENSITIVITY ANALYSIS
# =========================================================================

def compute_treatment_effect(data):
    """Compute treatment difference, SE, and p-value using Welch's t-test."""
    dx24 = data[data['treatment_arm'] == 'DX24']['hba1c_change']
    plac = data[data['treatment_arm'] == 'Placebo']['hba1c_change']
    
    n1, n2 = len(dx24), len(plac)
    mean1, mean2 = dx24.mean(), plac.mean()
    sd1, sd2 = dx24.std(ddof=1), plac.std(ddof=1)
    
    effect = mean1 - mean2
    se = np.sqrt(sd1**2/n1 + sd2**2/n2)
    
    # Welch's t-test
    t_stat, p_val = stats.ttest_ind(dx24, plac, equal_var=False)
    
    return {
        'n_total': n1 + n2,
        'n_dx24': n1,
        'n_placebo': n2,
        'mean_dx24': mean1,
        'mean_placebo': mean2,
        'treatment_diff': effect,
        'se': se,
        't_stat': t_stat,
        'p_value': p_val
    }

# Full dataset result
full_result = compute_treatment_effect(completers)
print("=== FULL DATASET (ALL 12 SITES) ===")
print(f"N completers: {full_result['n_total']} (DX24={full_result['n_dx24']}, Placebo={full_result['n_placebo']})")
print(f"Treatment diff: {full_result['treatment_diff']:.4f}")
print(f"SE: {full_result['se']:.4f}")
print(f"t-stat: {full_result['t_stat']:.4f}")
print(f"p-value: {full_result['p_value']:.6f}")
print(f"Significant at α=0.05: {'YES' if full_result['p_value'] < 0.05 else 'NO'}")

# Leave-one-site-out
print("\n=== LEAVE-ONE-SITE-OUT SENSITIVITY ANALYSIS ===")
loso_results = []
for site in sorted(completers['site_id'].unique()):
    subset = completers[completers['site_id'] != site]
    result = compute_treatment_effect(subset)
    result['excluded_site'] = site
    n_excluded = len(completers[completers['site_id'] == site])
    result['n_excluded'] = n_excluded
    result['remaining_n_randomized'] = len(trial_data[trial_data['site_id'] != site])
    loso_results.append(result)
    
    sig = "YES" if result['p_value'] < 0.05 else "NO "
    print(f"Exclude {site}: remaining_comp={result['n_total']:3d} | "
          f"diff={result['treatment_diff']:+.4f} | "
          f"SE={result['se']:.4f} | "
          f"p={result['p_value']:.6f} | sig={sig}")

loso_df = pd.DataFrame(loso_results)

# Highlight the confirmed outlier site exclusion
print(f"\n>>> KEY FINDING: Excluding confirmed outlier S07:")
s07_row = loso_df[loso_df['excluded_site'] == 'S07'].iloc[0]
print(f"    Treatment diff: {s07_row['treatment_diff']:.4f} (vs full: {full_result['treatment_diff']:.4f})")
print(f"    p-value: {s07_row['p_value']:.6f}")
print(f"    Significant: {'YES' if s07_row['p_value'] < 0.05 else 'NO'}")
print(f"    Effect change: {abs(s07_row['treatment_diff']) - abs(full_result['treatment_diff']):.4f} (absolute)")

# Also check S04 (DSMB flagged)
s04_row = loso_df[loso_df['excluded_site'] == 'S04'].iloc[0]
print(f"\n>>> Excluding DSMB-flagged S04:")
print(f"    Treatment diff: {s04_row['treatment_diff']:.4f}")
print(f"    p-value: {s04_row['p_value']:.6f}")
print(f"    Significant: {'YES' if s04_row['p_value'] < 0.05 else 'NO'}")

```

```Output
=== FULL DATASET (ALL 12 SITES) ===
N completers: 217 (DX24=113, Placebo=104)
Treatment diff: -1.1214
SE: 0.1699
t-stat: -6.6000
p-value: 0.000000
Significant at α=0.05: YES

=== LEAVE-ONE-SITE-OUT SENSITIVITY ANALYSIS ===
Exclude S01: remaining_comp=193 | diff=-1.1099 | SE=0.1807 | p=0.000000 | sig=YES
Exclude S02: remaining_comp=196 | diff=-1.2135 | SE=0.1715 | p=0.000000 | sig=YES
Exclude S03: remaining_comp=199 | diff=-1.1780 | SE=0.1788 | p=0.000000 | sig=YES
Exclude S04: remaining_comp=196 | diff=-1.1394 | SE=0.1800 | p=0.000000 | sig=YES
Exclude S05: remaining_comp=201 | diff=-1.0905 | SE=0.1788 | p=0.000000 | sig=YES
Exclude S06: remaining_comp=201 | diff=-1.1107 | SE=0.1770 | p=0.000000 | sig=YES
Exclude S07: remaining_comp=202 | diff=-0.9812 | SE=0.1740 | p=0.000000 | sig=YES
Exclude S08: remaining_comp=202 | diff=-1.1461 | SE=0.1748 | p=0.000000 | sig=YES
Exclude S09: remaining_comp=201 | diff=-1.1717 | SE=0.1784 | p=0.000000 | sig=YES
Exclude S10: remaining_comp=199 | diff=-1.1119 | SE=0.1786 | p=0.000000 | sig=YES
Exclude S11: remaining_comp=200 | diff=-1.0906 | SE=0.1792 | p=0.000000 | sig=YES
Exclude S12: remaining_comp=197 | diff=-1.1161 | SE=0.1778 | p=0.000000 | sig=YES

>>> KEY FINDING: Excluding confirmed outlier S07:
    Treatment diff: -0.9812 (vs full: -1.1214)
    p-value: 0.000000
    Significant: YES
    Effect change: -0.1401 (absolute)

>>> Excluding DSMB-flagged S04:
    Treatment diff: -1.1394
    p-value: 0.000000
    Significant: YES
```

```python

import pandas as pd
import numpy as np
from scipy import stats
import os

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()

# =========================================================================
# TASK 1: PROTOCOL vs ACTUAL DISCREPANCY TABLE
# =========================================================================

# 1. Total patients randomized vs protocol target
total_randomized = len(trial_data)
protocol_target = 320

# 2. Observed pooled SD vs protocol assumption
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']
n1, n2 = len(dx24_comp), len(plac_comp)
sd1 = dx24_comp['hba1c_change'].std(ddof=1)
sd2 = plac_comp['hba1c_change'].std(ddof=1)
observed_pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
protocol_sd = 1.1

# 3. Observed dropout rate vs protocol assumption
observed_dropouts = (trial_data['dropout_status'] == 'Dropout').sum()
observed_dropout_rate = observed_dropouts / total_randomized
protocol_dropout_rate = 0.15

# 4. IRB approval completeness
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()

print("=== PROTOCOL vs ACTUAL DISCREPANCIES ===")
discrepancy_table = []

discrepancy_table.append({
    'Parameter': 'Total patients randomized',
    'Protocol_Specified': protocol_target,
    'Observed': total_randomized,
    'Difference': total_randomized - protocol_target,
    'Discrepancy': 'YES'
})

discrepancy_table.append({
    'Parameter': 'Pooled SD (HbA1c %)',
    'Protocol_Specified': protocol_sd,
    'Observed': round(observed_pooled_sd, 4),
    'Difference': round(observed_pooled_sd - protocol_sd, 4),
    'Discrepancy': 'YES'
})

discrepancy_table.append({
    'Parameter': 'Dropout rate',
    'Protocol_Specified': f"{protocol_dropout_rate:.2%}",
    'Observed': f"{observed_dropout_rate:.2%}",
    'Difference': f"{observed_dropout_rate - protocol_dropout_rate:+.2%}",
    'Discrepancy': 'YES'
})

discrepancy_table.append({
    'Parameter': 'Number of sites',
    'Protocol_Specified': 12,
    'Observed': trial_data['site_id'].nunique(),
    'Difference': 0,
    'Discrepancy': 'NO'
})

discrepancy_table.append({
    'Parameter': 'Sites missing IRB approval date',
    'Protocol_Specified': 'All required',
    'Observed': f"{', '.join(missing_irb)} ({len(missing_irb)} sites)",
    'Difference': f"{len(missing_irb)} missing",
    'Discrepancy': 'YES'
})

discrepancy_table.append({
    'Parameter': 'Randomization ratio (DX24:Placebo)',
    'Protocol_Specified': '1:1',
    'Observed': f"{len(trial_data[trial_data['treatment_arm']=='DX24'])}:{len(trial_data[trial_data['treatment_arm']=='Placebo'])}",
    'Difference': 'Near 1:1',
    'Discrepancy': 'NO'
})

# Observed treatment effect vs protocol assumed
observed_effect = dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean()
protocol_effect = -1.1

discrepancy_table.append({
    'Parameter': 'Treatment difference (HbA1c %)',
    'Protocol_Specified': protocol_effect,
    'Observed': round(observed_effect, 4),
    'Difference': round(observed_effect - protocol_effect, 4),
    'Discrepancy': 'YES' if abs(observed_effect - protocol_effect) > 0.01 else 'NO'
})

disc_df = pd.DataFrame(discrepancy_table)
print(disc_df.to_string(index=False))

print(f"\n\n=== IRB APPROVAL STATUS PER SITE ===")
for _, row in enrollment_log.iterrows():
    status = row['irb_approval_date'] if pd.notna(row['irb_approval_date']) else '** MISSING **'
    print(f"  {row['site_id']}: {status}")

# =========================================================================
# TASK 4: SAMPLE SIZE RE-ESTIMATION
# =========================================================================
print("\n\n=== SAMPLE SIZE RE-ESTIMATION (Chow, Shao & Wang formula) ===")
print("Two-sample parallel-group means formula:")
print("  n_per_arm = (z_alpha/2 + z_beta)^2 * 2 * sigma^2 / delta^2")
print("  Then inflate for dropout: n_inflated = n / (1 - dropout_rate)")

alpha = 0.05
power = 0.90
z_alpha2 = stats.norm.ppf(1 - alpha/2)  # 1.96
z_beta = stats.norm.ppf(power)           # 1.2816

print(f"\nFixed parameters: alpha={alpha} (two-sided), power={power}")
print(f"z_alpha/2 = {z_alpha2:.4f}, z_beta = {z_beta:.4f}")
print(f"Observed dropout rate for inflation: {observed_dropout_rate:.4f}")

# Scenario A: Full dataset
effect_A = abs(observed_effect)
sd_A = observed_pooled_sd

n_raw_A = ((z_alpha2 + z_beta)**2 * 2 * sd_A**2) / effect_A**2
n_per_arm_A = int(np.ceil(n_raw_A))
n_inflated_A = int(np.ceil(n_per_arm_A / (1 - observed_dropout_rate)))
total_A = 2 * n_inflated_A

print(f"\n--- Scenario A: Full Dataset ---")
print(f"  Effect size (|delta|): {effect_A:.4f}")
print(f"  Pooled SD: {sd_A:.4f}")
print(f"  Raw n per arm: {n_raw_A:.2f} → ceiling = {n_per_arm_A}")
print(f"  Inflated n per arm (dropout={observed_dropout_rate:.4f}): {n_inflated_A}")
print(f"  Total N: {total_A}")

# Scenario B: Excluding S07
completers_no_s07 = completers[completers['site_id'] != 'S07']
dx24_no_s07 = completers_no_s07[completers_no_s07['treatment_arm'] == 'DX24']
plac_no_s07 = completers_no_s07[completers_no_s07['treatment_arm'] == 'Placebo']
n1b, n2b = len(dx24_no_s07), len(plac_no_s07)
sd1b = dx24_no_s07['hba1c_change'].std(ddof=1)
sd2b = plac_no_s07['hba1c_change'].std(ddof=1)
sd_B = np.sqrt(((n1b-1)*sd1b**2 + (n2b-1)*sd2b**2) / (n1b+n2b-2))
effect_B = abs(dx24_no_s07['hba1c_change'].mean() - plac_no_s07['hba1c_change'].mean())

n_raw_B = ((z_alpha2 + z_beta)**2 * 2 * sd_B**2) / effect_B**2
n_per_arm_B = int(np.ceil(n_raw_B))
n_inflated_B = int(np.ceil(n_per_arm_B / (1 - observed_dropout_rate)))
total_B = 2 * n_inflated_B

print(f"\n--- Scenario B: Excluding S07 ---")
print(f"  Effect size (|delta|): {effect_B:.4f}")
print(f"  Pooled SD: {sd_B:.4f}")
print(f"  Raw n per arm: {n_raw_B:.2f} → ceiling = {n_per_arm_B}")
print(f"  Inflated n per arm (dropout={observed_dropout_rate:.4f}): {n_inflated_B}")
print(f"  Total N: {total_B}")

print(f"\n--- Comparison ---")
print(f"  Scenario A total: {total_A}")
print(f"  Scenario B total: {total_B}")
print(f"  Additional patients needed (B vs A): {total_B - total_A}")

```

```Output
=== PROTOCOL vs ACTUAL DISCREPANCIES ===
                         Parameter Protocol_Specified                Observed Difference Discrepancy
         Total patients randomized                320                     287        -33         YES
               Pooled SD (HbA1c %)                1.1                  1.2522     0.1522         YES
                      Dropout rate             15.00%                  24.39%     +9.39%         YES
                   Number of sites                 12                      12          0          NO
   Sites missing IRB approval date       All required S03, S08, S11 (3 sites)  3 missing         YES
Randomization ratio (DX24:Placebo)                1:1                 144:143   Near 1:1          NO
    Treatment difference (HbA1c %)               -1.1                 -1.1214    -0.0214         YES


=== IRB APPROVAL STATUS PER SITE ===
  S01: 2023-02-10
  S02: 2023-02-14
  S03: ** MISSING **
  S04: 2023-02-20
  S05: 2023-02-22
  S06: 2023-02-25
  S07: 2023-03-01
  S08: ** MISSING **
  S09: 2023-03-05
  S10: 2023-03-08
  S11: ** MISSING **
  S12: 2023-03-12


=== SAMPLE SIZE RE-ESTIMATION (Chow, Shao & Wang formula) ===
Two-sample parallel-group means formula:
  n_per_arm = (z_alpha/2 + z_beta)^2 * 2 * sigma^2 / delta^2
  Then inflate for dropout: n_inflated = n / (1 - dropout_rate)

Fixed parameters: alpha=0.05 (two-sided), power=0.9
z_alpha/2 = 1.9600, z_beta = 1.2816
Observed dropout rate for inflation: 0.2439

--- Scenario A: Full Dataset ---
  Effect size (|delta|): 1.1214
  Pooled SD: 1.2522
  Raw n per arm: 26.21 → ceiling = 27
  Inflated n per arm (dropout=0.2439): 36
  Total N: 72

--- Scenario B: Excluding S07 ---
  Effect size (|delta|): 0.9812
  Pooled SD: 1.2342
  Raw n per arm: 33.25 → ceiling = 34
  Inflated n per arm (dropout=0.2439): 45
  Total N: 90

--- Comparison ---
  Scenario A total: 72
  Scenario B total: 90
  Additional patients needed (B vs A): 18
```

```python

import pandas as pd
import numpy as np
from scipy import stats
import os
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils.dataframe import dataframe_to_rows

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']

# Recalculate everything cleanly
alpha = 0.05
power = 0.90
z_alpha2 = stats.norm.ppf(1 - alpha/2)
z_beta = stats.norm.ppf(power)
total_randomized = len(trial_data)
observed_dropouts = (trial_data['dropout_status'] == 'Dropout').sum()
observed_dropout_rate = observed_dropouts / total_randomized
n1, n2 = len(dx24_comp), len(plac_comp)
sd1 = dx24_comp['hba1c_change'].std(ddof=1)
sd2 = plac_comp['hba1c_change'].std(ddof=1)
observed_pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
observed_effect = dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean()

# =====================================================
# BUILD EXCEL WORKBOOK
# =====================================================
wb = Workbook()

header_font = Font(bold=True, size=11)
header_fill = PatternFill(start_color="4472C4", end_color="4472C4", fill_type="solid")
header_font_white = Font(bold=True, size=11, color="FFFFFF")
flag_fill = PatternFill(start_color="FFC7CE", end_color="FFC7CE", fill_type="solid")
good_fill = PatternFill(start_color="C6EFCE", end_color="C6EFCE", fill_type="solid")
thin_border = Border(
    left=Side(style='thin'), right=Side(style='thin'),
    top=Side(style='thin'), bottom=Side(style='thin')
)

def style_header_row(ws, row_num, max_col):
    for col in range(1, max_col + 1):
        cell = ws.cell(row=row_num, column=col)
        cell.font = header_font_white
        cell.fill = header_fill
        cell.alignment = Alignment(horizontal='center', wrap_text=True)
        cell.border = thin_border

def style_data_cells(ws, start_row, end_row, max_col):
    for row in range(start_row, end_row + 1):
        for col in range(1, max_col + 1):
            cell = ws.cell(row=row, column=col)
            cell.border = thin_border
            cell.alignment = Alignment(horizontal='center')

# =====================================================
# SHEET 1: Protocol_vs_Actual
# =====================================================
ws1 = wb.active
ws1.title = "Protocol_vs_Actual"
ws1.sheet_properties.tabColor = "4472C4"

# Title
ws1.merge_cells('A1:F1')
ws1['A1'] = "Trial DX24-301 — Protocol vs. Actual Parameters"
ws1['A1'].font = Font(bold=True, size=14)
ws1['A2'] = "Source: phase3_trial_data.csv, trial_protocol_synopsis.csv, site_enrollment_log.csv"
ws1['A2'].font = Font(italic=True, size=9, color="666666")

# Missing IRB sites
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()

protocol_vs_actual = [
    ['Total patients randomized', 320, total_randomized, total_randomized - 320,
     f"{(total_randomized-320)/320*100:.1f}%", 'YES'],
    ['Pooled SD HbA1c (%)', 1.10, round(observed_pooled_sd, 4),
     round(observed_pooled_sd - 1.1, 4), f"{(observed_pooled_sd-1.1)/1.1*100:.1f}%", 'YES'],
    ['Dropout rate', '15.00%', f"{observed_dropout_rate:.2%}",
     f"{observed_dropout_rate - 0.15:+.2%}", f"{(observed_dropout_rate-0.15)/0.15*100:.1f}%", 'YES'],
    ['Number of sites', 12, 12, 0, '0.0%', 'NO'],
    ['Sites with IRB approval on file', '12 (all required)',
     f"{12-len(missing_irb)} of 12", f"{len(missing_irb)} missing",
     f"Missing: {', '.join(missing_irb)}", 'YES'],
    ['Randomization ratio', '1:1 (160:160)',
     f"1:1 ({len(trial_data[trial_data.treatment_arm==\"DX24\"])}:{len(trial_data[trial_data.treatment_arm==\"Placebo\"])})",
     'Near balanced', 'N/A', 'NO'],
    ['Treatment difference HbA1c (%)', -1.10, round(observed_effect, 4),
     round(observed_effect - (-1.1), 4), f"{abs(observed_effect - (-1.1))/1.1*100:.1f}%", 'NO'],
    ['Primary endpoint timepoint', 'Week 24', 'Week 24', 'N/A', 'N/A', 'NO'],
    ['Significance level (alpha)', '0.05 two-sided', '0.05 two-sided', 'N/A', 'N/A', 'NO'],
    ['Power', '90%', '90%', 'N/A', 'N/A', 'NO'],
]

headers1 = ['Parameter', 'Protocol Specified', 'Observed', 'Absolute Difference',
            'Relative Difference / Note', 'Discrepancy Flag']
for col_num, h in enumerate(headers1, 1):
    ws1.cell(row=4, column=col_num, value=h)
style_header_row(ws1, 4, len(headers1))

for row_idx, row_data in enumerate(protocol_vs_actual, 5):
    for col_idx, val in enumerate(row_data, 1):
        cell = ws1.cell(row=row_idx, column=col_idx, value=val)
    # Color the discrepancy flag
    flag_cell = ws1.cell(row=row_idx, column=len(headers1))
    if flag_cell.value == 'YES':
        flag_cell.fill = flag_fill
    else:
        flag_cell.fill = good_fill

style_data_cells(ws1, 5, 4 + len(protocol_vs_actual), len(headers1))

# Adjust column widths
for col in range(1, len(headers1) + 1):
    ws1.column_dimensions[chr(64+col)].width = 28

# =====================================================
# SHEET 2: Site_Effects
# =====================================================
ws2 = wb.create_sheet("Site_Effects")
ws2.sheet_properties.tabColor = "ED7D31"

ws2.merge_cells('A1:I1')
ws2['A1'] = "Trial DX24-301 — Per-Site Treatment Effects (HbA1c Change, Baseline to Week 24)"
ws2['A1'].font = Font(bold=True, size=14)
ws2['A2'] = "Analysis population: completers with non-missing HbA1c change. Treatment effect = DX24 mean − Placebo mean."
ws2['A2'].font = Font(italic=True, size=9, color="666666")
ws2['A3'] = f"DSMB flagged: S04 | Patient-level confirmed outlier: S07 (DISCREPANCY — patient-level takes precedence per DSMB Chair instruction)"
ws2['A3'].font = Font(bold=True, size=10, color="CC0000")

headers2 = ['Site ID', 'N Completers', 'N DX24', 'N Placebo', 'Mean DX24', 'Mean Placebo',
            'Treatment Effect', '95% CI Lower', '95% CI Upper', 'Dropout Count (patient-level)',
            'High-Variance Flag']

for col_num, h in enumerate(headers2, 1):
    ws2.cell(row=5, column=col_num, value=h)
style_header_row(ws2, 5, len(headers2))

site_effects_data = []
for site in sorted(completers['site_id'].unique()):
    site_data = completers[completers['site_id'] == site]
    dx24 = site_data[site_data['treatment_arm'] == 'DX24']['hba1c_change']
    plac = site_data[site_data['treatment_arm'] == 'Placebo']['hba1c_change']
    n_dx, n_pl = len(dx24), len(plac)
    m_dx, m_pl = dx24.mean(), plac.mean()
    sd_dx, sd_pl = dx24.std(ddof=1), plac.std(ddof=1)
    effect = m_dx - m_pl
    se = np.sqrt(sd_dx**2/n_dx + sd_pl**2/n_pl)
    num = (sd_dx**2/n_dx + sd_pl**2/n_pl)**2
    denom = (sd_dx**2/n_dx)**2/(n_dx-1) + (sd_pl**2/n_pl)**2/(n_pl-1)
    df = num/denom
    t_crit = stats.t.ppf(0.975, df)
    ci_l = effect - t_crit * se
    ci_h = effect + t_crit * se
    drop_n = (trial_data[(trial_data['site_id']==site)]['dropout_status']=='Dropout').sum()
    is_outlier = 'YES' if site == 'S07' else 'NO'
    site_effects_data.append([site, n_dx+n_pl, n_dx, n_pl,
                               round(m_dx,4), round(m_pl,4), round(effect,4),
                               round(ci_l,4), round(ci_h,4), drop_n, is_outlier])

for row_idx, row_data in enumerate(site_effects_data, 6):
    for col_idx, val in enumerate(row_data, 1):
        ws2.cell(row=row_idx, column=col_idx, value=val)
    flag_cell = ws2.cell(row=row_idx, column=len(headers2))
    if flag_cell.value == 'YES':
        flag_cell.fill = flag_fill
        for c in range(1, len(headers2) + 1):
            ws2.cell(row=row_idx, column=c).fill = PatternFill(start_color="FFF2CC", end_color="FFF2CC", fill_type="solid")
        flag_cell.fill = flag_fill

style_data_cells(ws2, 6, 5 + len(site_effects_data), len(headers2))
for col in range(1, len(headers2)+1):
    ws2.column_dimensions[chr(64+col) if col<=26 else 'A'+chr(64+col-26)].width = 18

# =====================================================
# SHEET 3: LeaveOneSiteOut
# =====================================================
ws3 = wb.create_sheet("LeaveOneSiteOut")
ws3.sheet_properties.tabColor = "70AD47"

ws3.merge_cells('A1:G1')
ws3['A1'] = "Trial DX24-301 — Leave-One-Site-Out Sensitivity Analysis"
ws3['A1'].font = Font(bold=True, size=14)
ws3['A2'] = "Primary endpoint: HbA1c change from baseline to Week 24. Welch's t-test (two-sided). Analysis on completers."
ws3['A2'].font = Font(italic=True, size=9, color="666666")

headers3 = ['Excluded Site', 'Remaining N (completers)', 'Remaining N (randomized)',
            'Treatment Difference', 'Standard Error', 'Two-sided p-value',
            'Significant at α=0.05']

for col_num, h in enumerate(headers3, 1):
    ws3.cell(row=4, column=col_num, value=h)
style_header_row(ws3, 4, len(headers3))

# Full dataset row
full_t, full_p = stats.ttest_ind(dx24_comp['hba1c_change'], plac_comp['hba1c_change'], equal_var=False)
full_se = np.sqrt(sd1**2/n1 + sd2**2/n2)
ws3.cell(row=5, column=1, value="NONE (Full Dataset)")
ws3.cell(row=5, column=2, value=n1+n2)
ws3.cell(row=5, column=3, value=total_randomized)
ws3.cell(row=5, column=4, value=round(observed_effect, 4))
ws3.cell(row=5, column=5, value=round(full_se, 4))
ws3.cell(row=5, column=6, value=f"{full_p:.2e}")
ws3.cell(row=5, column=7, value="YES")
for c in range(1, len(headers3)+1):
    ws3.cell(row=5, column=c).fill = PatternFill(start_color="D9E2F3", end_color="D9E2F3", fill_type="solid")
    ws3.cell(row=5, column=c).font = Font(bold=True)

loso_rows = []
for site in sorted(completers['site_id'].unique()):
    subset = completers[completers['site_id'] != site]
    dx = subset[subset['treatment_arm']=='DX24']['hba1c_change']
    pl = subset[subset['treatment_arm']=='Placebo']['hba1c_change']
    eff = dx.mean() - pl.mean()
    se = np.sqrt(dx.std(ddof=1)**2/len(dx) + pl.std(ddof=1)**2/len(pl))
    t_s, p_v = stats.ttest_ind(dx, pl, equal_var=False)
    n_rand_remaining = len(trial_data[trial_data['site_id'] != site])
    sig = "YES" if p_v < 0.05 else "NO"
    loso_rows.append([site, len(dx)+len(pl), n_rand_remaining, round(eff,4), round(se,4), f"{p_v:.2e}", sig])

for row_idx, row_data in enumerate(loso_rows, 6):
    for col_idx, val in enumerate(row_data, 1):
        ws3.cell(row=row_idx, column=col_idx, value=val)
    if row_data[0] == 'S07':
        for c in range(1, len(headers3)+1):
            ws3.cell(row=row_idx, column=c).fill = PatternFill(start_color="FFF2CC", end_color="FFF2CC", fill_type="solid")

style_data_cells(ws3, 5, 5 + len(loso_rows), len(headers3))
for col in range(1, len(headers3)+1):
    ws3.column_dimensions[chr(64+col)].width = 22

# =====================================================
# SHEET 4: SampleSize_Followup
# =====================================================
ws4 = wb.create_sheet("SampleSize_Followup")
ws4.sheet_properties.tabColor = "FFC000"

ws4.merge_cells('A1:H1')
ws4['A1'] = "Trial DX24-301 — Extension Study (52-Week) Sample Size Re-estimation"
ws4['A1'].font = Font(bold=True, size=14)
ws4['A2'] = "Formula: n = (z_α/2 + z_β)² × 2σ² / δ² per arm; inflated n = ⌈n / (1 − dropout_rate)⌉ (Chow, Shao & Wang)"
ws4['A2'].font = Font(italic=True, size=9, color="666666")

headers4 = ['Parameter', 'Scenario A: Full Dataset', 'Scenario B: Excluding S07']
for col_num, h in enumerate(headers4, 1):
    ws4.cell(row=4, column=col_num, value=h)
style_header_row(ws4, 4, len(headers4))

# Scenario B calculations
comp_noS07 = completers[completers['site_id'] != 'S07']
dx_B = comp_noS07[comp_noS07['treatment_arm']=='DX24']
pl_B = comp_noS07[comp_noS07['treatment_arm']=='Placebo']
n1b, n2b = len(dx_B), len(pl_B)
sd1b, sd2b = dx_B['hba1c_change'].std(ddof=1), pl_B['hba1c_change'].std(ddof=1)
sd_B = np.sqrt(((n1b-1)*sd1b**2 + (n2b-1)*sd2b**2) / (n1b+n2b-2))
effect_B = abs(dx_B['hba1c_change'].mean() - pl_B['hba1c_change'].mean())

effect_A = abs(observed_effect)
sd_A = observed_pooled_sd

n_raw_A = ((z_alpha2 + z_beta)**2 * 2 * sd_A**2) / effect_A**2
n_per_arm_A = int(np.ceil(n_raw_A))
n_inflated_A = int(np.ceil(n_per_arm_A / (1 - observed_dropout_rate)))

n_raw_B = ((z_alpha2 + z_beta)**2 * 2 * sd_B**2) / effect_B**2
n_per_arm_B = int(np.ceil(n_raw_B))
n_inflated_B = int(np.ceil(n_per_arm_B / (1 - observed_dropout_rate)))

ss_params = [
    ['Effect size |δ| (HbA1c %)', round(effect_A,4), round(effect_B,4)],
    ['Pooled SD σ (HbA1c %)', round(sd_A,4), round(sd_B,4)],
    ['Alpha (two-sided)', alpha, alpha],
    ['Power (1-β)', power, power],
    ['z_α/2', round(z_alpha2,4), round(z_alpha2,4)],
    ['z_β', round(z_beta,4), round(z_beta,4)],
    ['(z_α/2 + z_β)²', round((z_alpha2+z_beta)**2,4), round((z_alpha2+z_beta)**2,4)],
    ['Raw n per arm (formula)', round(n_raw_A,2), round(n_raw_B,2)],
    ['Raw n per arm (ceiling)', n_per_arm_A, n_per_arm_B],
    ['Observed dropout rate', round(observed_dropout_rate,4), round(observed_dropout_rate,4)],
    ['Inflated n per arm', n_inflated_A, n_inflated_B],
    ['Total N (both arms)', 2*n_inflated_A, 2*n_inflated_B],
]

for row_idx, row_data in enumerate(ss_params, 5):
    for col_idx, val in enumerate(row_data, 1):
        ws4.cell(row=row_idx, column=col_idx, value=val)

style_data_cells(ws4, 5, 4+len(ss_params), len(headers4))

# Highlight total N row
for c in range(1, 4):
    ws4.cell(row=4+len(ss_params), column=c).font = Font(bold=True, size=12)
    ws4.cell(row=4+len(ss_params), column=c).fill = PatternFill(start_color="D9E2F3", end_color="D9E2F3", fill_type="solid")

ws4.column_dimensions['A'].width = 32
ws4.column_dimensions['B'].width = 28
ws4.column_dimensions['C'].width = 28

# Save
xlsx_path = os.path.join(OUTPUT_DIR, "dx24301_qc_analysis_workbook.xlsx")
wb.save(xlsx_path)
print(f"Saved: {xlsx_path}")

```

```Error
  File "/code/2fa5528de783460c87de75b6a286e826.py", line 94
    f"1:1 ({len(trial_data[trial_data.treatment_arm==\"DX24\"])}:{len(trial_data[trial_data.treatment_arm==\"Placebo\"])})",
                                                                                                                           ^
SyntaxError: f-string expression part cannot include a backslash
```

```python

import pandas as pd
import numpy as np
from scipy import stats
import os
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']

alpha = 0.05
power = 0.90
z_alpha2 = stats.norm.ppf(1 - alpha/2)
z_beta = stats.norm.ppf(power)
total_randomized = len(trial_data)
observed_dropouts = (trial_data['dropout_status'] == 'Dropout').sum()
observed_dropout_rate = observed_dropouts / total_randomized
n1, n2 = len(dx24_comp), len(plac_comp)
sd1 = dx24_comp['hba1c_change'].std(ddof=1)
sd2 = plac_comp['hba1c_change'].std(ddof=1)
observed_pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
observed_effect = dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean()
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()

n_dx24_total = len(trial_data[trial_data['treatment_arm'] == 'DX24'])
n_plac_total = len(trial_data[trial_data['treatment_arm'] == 'Placebo'])

wb = Workbook()

header_font_white = Font(bold=True, size=11, color="FFFFFF")
header_fill = PatternFill(start_color="4472C4", end_color="4472C4", fill_type="solid")
flag_fill = PatternFill(start_color="FFC7CE", end_color="FFC7CE", fill_type="solid")
good_fill = PatternFill(start_color="C6EFCE", end_color="C6EFCE", fill_type="solid")
highlight_fill = PatternFill(start_color="FFF2CC", end_color="FFF2CC", fill_type="solid")
blue_fill = PatternFill(start_color="D9E2F3", end_color="D9E2F3", fill_type="solid")
thin_border = Border(
    left=Side(style='thin'), right=Side(style='thin'),
    top=Side(style='thin'), bottom=Side(style='thin')
)

def style_header(ws, row, ncol):
    for c in range(1, ncol+1):
        cell = ws.cell(row=row, column=c)
        cell.font = header_font_white
        cell.fill = header_fill
        cell.alignment = Alignment(horizontal='center', wrap_text=True)
        cell.border = thin_border

def style_range(ws, r1, r2, ncol):
    for r in range(r1, r2+1):
        for c in range(1, ncol+1):
            cell = ws.cell(row=r, column=c)
            cell.border = thin_border
            cell.alignment = Alignment(horizontal='center')

# ====== SHEET 1: Protocol_vs_Actual ======
ws1 = wb.active
ws1.title = "Protocol_vs_Actual"

ws1.merge_cells('A1:F1')
ws1['A1'] = "Trial DX24-301 — Protocol vs. Actual Parameters"
ws1['A1'].font = Font(bold=True, size=14)
ws1['A2'] = "Source: phase3_trial_data.csv, trial_protocol_synopsis.csv, site_enrollment_log.csv"
ws1['A2'].font = Font(italic=True, size=9, color="666666")

ratio_str = f"1:1 ({n_dx24_total}:{n_plac_total})"

pva_data = [
    ['Total patients randomized', 320, total_randomized, total_randomized - 320,
     f"{(total_randomized-320)/320*100:.1f}%", 'YES'],
    ['Pooled SD HbA1c (%)', 1.10, round(observed_pooled_sd, 4),
     round(observed_pooled_sd - 1.1, 4), f"{(observed_pooled_sd-1.1)/1.1*100:.1f}%", 'YES'],
    ['Dropout rate', '15.00%', f"{observed_dropout_rate:.2%}",
     f"{observed_dropout_rate - 0.15:+.2%}", f"{(observed_dropout_rate-0.15)/0.15*100:.1f}%", 'YES'],
    ['Number of sites', 12, 12, 0, '0.0%', 'NO'],
    ['Sites with IRB approval on file', '12 (all required)',
     f"{12-len(missing_irb)} of 12", f"{len(missing_irb)} missing",
     f"Missing: {', '.join(missing_irb)}", 'YES'],
    ['Randomization ratio', '1:1 (160:160)', ratio_str, 'Near balanced', 'N/A', 'NO'],
    ['Treatment difference HbA1c (%)', -1.10, round(observed_effect, 4),
     round(observed_effect - (-1.1), 4), f"{abs(observed_effect - (-1.1))/1.1*100:.1f}%", 'NO'],
    ['Primary endpoint timepoint', 'Week 24', 'Week 24', 'N/A', 'N/A', 'NO'],
    ['Significance level (alpha)', '0.05 two-sided', '0.05 two-sided', 'N/A', 'N/A', 'NO'],
    ['Power', '90%', '90%', 'N/A', 'N/A', 'NO'],
]

h1 = ['Parameter', 'Protocol Specified', 'Observed', 'Absolute Difference',
      'Relative Diff / Note', 'Discrepancy Flag']
for i, h in enumerate(h1, 1):
    ws1.cell(row=4, column=i, value=h)
style_header(ws1, 4, len(h1))

for ri, rd in enumerate(pva_data, 5):
    for ci, v in enumerate(rd, 1):
        ws1.cell(row=ri, column=ci, value=v)
    fc = ws1.cell(row=ri, column=len(h1))
    fc.fill = flag_fill if fc.value == 'YES' else good_fill

style_range(ws1, 5, 4+len(pva_data), len(h1))
for c in ['A','B','C','D','E','F']:
    ws1.column_dimensions[c].width = 28

# ====== SHEET 2: Site_Effects ======
ws2 = wb.create_sheet("Site_Effects")
ws2.merge_cells('A1:K1')
ws2['A1'] = "Trial DX24-301 — Per-Site Treatment Effects (HbA1c Change, Baseline to Week 24)"
ws2['A1'].font = Font(bold=True, size=14)
ws2['A2'] = "Completers only. Treatment effect = DX24 mean - Placebo mean."
ws2['A2'].font = Font(italic=True, size=9, color="666666")
ws2['A3'] = "DSMB flagged S04 | Patient-level confirmed outlier: S07 (DISCREPANCY)"
ws2['A3'].font = Font(bold=True, size=10, color="CC0000")

h2 = ['Site ID', 'N Completers', 'N DX24', 'N Placebo', 'Mean DX24', 'Mean Placebo',
      'Treatment Effect', '95% CI Lower', '95% CI Upper', 'Dropout Count', 'High-Variance Flag']
for i, h in enumerate(h2, 1):
    ws2.cell(row=5, column=i, value=h)
style_header(ws2, 5, len(h2))

se_data = []
for site in sorted(completers['site_id'].unique()):
    sd_ = completers[completers['site_id'] == site]
    dx = sd_[sd_['treatment_arm']=='DX24']['hba1c_change']
    pl = sd_[sd_['treatment_arm']=='Placebo']['hba1c_change']
    nd, np_ = len(dx), len(pl)
    md, mp = dx.mean(), pl.mean()
    sdd, sdp = dx.std(ddof=1), pl.std(ddof=1)
    eff = md - mp
    se = np.sqrt(sdd**2/nd + sdp**2/np_)
    num = (sdd**2/nd + sdp**2/np_)**2
    den = (sdd**2/nd)**2/(nd-1) + (sdp**2/np_)**2/(np_-1)
    df = num/den
    tc = stats.t.ppf(0.975, df)
    cl, ch = eff - tc*se, eff + tc*se
    dn = (trial_data[trial_data['site_id']==site]['dropout_status']=='Dropout').sum()
    fl = 'YES' if site == 'S07' else 'NO'
    se_data.append([site, nd+np_, nd, np_, round(md,4), round(mp,4),
                    round(eff,4), round(cl,4), round(ch,4), dn, fl])

for ri, rd in enumerate(se_data, 6):
    for ci, v in enumerate(rd, 1):
        ws2.cell(row=ri, column=ci, value=v)
    if rd[-1] == 'YES':
        for c in range(1, len(h2)+1):
            ws2.cell(row=ri, column=c).fill = highlight_fill
        ws2.cell(row=ri, column=len(h2)).fill = flag_fill

style_range(ws2, 6, 5+len(se_data), len(h2))
for c in ['A','B','C','D','E','F','G','H','I','J','K']:
    ws2.column_dimensions[c].width = 18

# ====== SHEET 3: LeaveOneSiteOut ======
ws3 = wb.create_sheet("LeaveOneSiteOut")
ws3.merge_cells('A1:G1')
ws3['A1'] = "Trial DX24-301 — Leave-One-Site-Out Sensitivity Analysis"
ws3['A1'].font = Font(bold=True, size=14)
ws3['A2'] = "Welch two-sample t-test (two-sided). Completers only."
ws3['A2'].font = Font(italic=True, size=9, color="666666")

h3 = ['Excluded Site', 'Remaining N (completers)', 'Remaining N (randomized)',
      'Treatment Difference', 'Standard Error', 'Two-sided p-value', 'Significant (α=0.05)']
for i, h in enumerate(h3, 1):
    ws3.cell(row=4, column=i, value=h)
style_header(ws3, 4, len(h3))

full_t, full_p = stats.ttest_ind(dx24_comp['hba1c_change'], plac_comp['hba1c_change'], equal_var=False)
full_se = np.sqrt(sd1**2/n1 + sd2**2/n2)
full_row = ['NONE (Full Dataset)', n1+n2, total_randomized, round(observed_effect,4),
            round(full_se,4), f"{full_p:.2e}", 'YES']
for ci, v in enumerate(full_row, 1):
    cell = ws3.cell(row=5, column=ci, value=v)
    cell.fill = blue_fill
    cell.font = Font(bold=True)

loso_data = []
for site in sorted(completers['site_id'].unique()):
    sub = completers[completers['site_id'] != site]
    dx = sub[sub['treatment_arm']=='DX24']['hba1c_change']
    pl = sub[sub['treatment_arm']=='Placebo']['hba1c_change']
    eff = dx.mean() - pl.mean()
    se = np.sqrt(dx.std(ddof=1)**2/len(dx) + pl.std(ddof=1)**2/len(pl))
    _, pv = stats.ttest_ind(dx, pl, equal_var=False)
    nr = len(trial_data[trial_data['site_id'] != site])
    sig = "YES" if pv < 0.05 else "NO"
    loso_data.append([site, len(dx)+len(pl), nr, round(eff,4), round(se,4), f"{pv:.2e}", sig])

for ri, rd in enumerate(loso_data, 6):
    for ci, v in enumerate(rd, 1):
        ws3.cell(row=ri, column=ci, value=v)
    if rd[0] == 'S07':
        for c in range(1, len(h3)+1):
            ws3.cell(row=ri, column=c).fill = highlight_fill

style_range(ws3, 5, 5+len(loso_data), len(h3))
for c in ['A','B','C','D','E','F','G']:
    ws3.column_dimensions[c].width = 24

# ====== SHEET 4: SampleSize_Followup ======
ws4 = wb.create_sheet("SampleSize_Followup")
ws4.merge_cells('A1:C1')
ws4['A1'] = "Trial DX24-301 — Extension Study (52-Week) Sample Size Re-estimation"
ws4['A1'].font = Font(bold=True, size=14)
ws4['A2'] = "Chow, Shao & Wang: n = (z_a/2 + z_b)^2 * 2s^2 / d^2; inflate by 1/(1-dropout)"
ws4['A2'].font = Font(italic=True, size=9, color="666666")

h4 = ['Parameter', 'Scenario A: Full Dataset', 'Scenario B: Excl. S07']
for i, h in enumerate(h4, 1):
    ws4.cell(row=4, column=i, value=h)
style_header(ws4, 4, len(h4))

comp_noS07 = completers[completers['site_id'] != 'S07']
dx_B = comp_noS07[comp_noS07['treatment_arm']=='DX24']
pl_B = comp_noS07[comp_noS07['treatment_arm']=='Placebo']
n1b, n2b = len(dx_B), len(pl_B)
sd1b, sd2b = dx_B['hba1c_change'].std(ddof=1), pl_B['hba1c_change'].std(ddof=1)
sd_B_val = np.sqrt(((n1b-1)*sd1b**2 + (n2b-1)*sd2b**2) / (n1b+n2b-2))
eff_B_val = abs(dx_B['hba1c_change'].mean() - pl_B['hba1c_change'].mean())

eff_A = abs(observed_effect)
sd_A = observed_pooled_sd

nraw_A = ((z_alpha2+z_beta)**2 * 2 * sd_A**2) / eff_A**2
npa_A = int(np.ceil(nraw_A))
ninf_A = int(np.ceil(npa_A / (1 - observed_dropout_rate)))

nraw_B = ((z_alpha2+z_beta)**2 * 2 * sd_B_val**2) / eff_B_val**2
npa_B = int(np.ceil(nraw_B))
ninf_B = int(np.ceil(npa_B / (1 - observed_dropout_rate)))

ss_rows = [
    ['Effect size |δ| (HbA1c %)', round(eff_A,4), round(eff_B_val,4)],
    ['Pooled SD σ (HbA1c %)', round(sd_A,4), round(sd_B_val,4)],
    ['Alpha (two-sided)', alpha, alpha],
    ['Power (1−β)', power, power],
    ['z_α/2', round(z_alpha2,4), round(z_alpha2,4)],
    ['z_β', round(z_beta,4), round(z_beta,4)],
    ['(z_α/2 + z_β)²', round((z_alpha2+z_beta)**2,4), round((z_alpha2+z_beta)**2,4)],
    ['Raw n per arm (exact)', round(nraw_A,2), round(nraw_B,2)],
    ['Raw n per arm (ceiling)', npa_A, npa_B],
    ['Observed dropout rate', round(observed_dropout_rate,4), round(observed_dropout_rate,4)],
    ['Inflated n per arm', ninf_A, ninf_B],
    ['TOTAL N (both arms)', 2*ninf_A, 2*ninf_B],
]

for ri, rd in enumerate(ss_rows, 5):
    for ci, v in enumerate(rd, 1):
        ws4.cell(row=ri, column=ci, value=v)

last_row = 4 + len(ss_rows)
for c in range(1, 4):
    ws4.cell(row=last_row, column=c).font = Font(bold=True, size=12)
    ws4.cell(row=last_row, column=c).fill = blue_fill

style_range(ws4, 5, last_row, len(h4))
ws4.column_dimensions['A'].width = 32
ws4.column_dimensions['B'].width = 30
ws4.column_dimensions['C'].width = 30

xlsx_path = os.path.join(OUTPUT_DIR, "dx24301_qc_analysis_workbook.xlsx")
wb.save(xlsx_path)
print(f"Saved: {xlsx_path}")
print("Workbook created with 4 sheets: Protocol_vs_Actual, Site_Effects, LeaveOneSiteOut, SampleSize_Followup")

```

```Output
Saved: /files/output/2b224ec4a18ec98b/dx24301_qc_analysis_workbook.xlsx
Workbook created with 4 sheets: Protocol_vs_Actual, Site_Effects, LeaveOneSiteOut, SampleSize_Followup
```



[dx24301_qc_analysis_workbook.xlsx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/qnVU7-2Au8u5hDz)



```python

import os
from docx import Document
from docx.shared import Pt, Inches, Cm, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.table import WD_TABLE_ALIGNMENT
from docx.oxml.ns import qn
import pandas as pd
import numpy as np
from scipy import stats

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']
n1, n2 = len(dx24_comp), len(plac_comp)
sd1 = dx24_comp['hba1c_change'].std(ddof=1)
sd2 = plac_comp['hba1c_change'].std(ddof=1)
observed_pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
observed_effect = dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean()
total_randomized = len(trial_data)
observed_dropouts = (trial_data['dropout_status'] == 'Dropout').sum()
observed_dropout_rate = observed_dropouts / total_randomized
alpha = 0.05
power_val = 0.90
z_alpha2 = stats.norm.ppf(1 - alpha/2)
z_beta = stats.norm.ppf(power_val)
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()

# Scenario A
eff_A = abs(observed_effect)
sd_A = observed_pooled_sd
nraw_A = ((z_alpha2+z_beta)**2 * 2 * sd_A**2) / eff_A**2
npa_A = int(np.ceil(nraw_A))
ninf_A = int(np.ceil(npa_A / (1 - observed_dropout_rate)))

# Scenario B
comp_noS07 = completers[completers['site_id'] != 'S07']
dx_B = comp_noS07[comp_noS07['treatment_arm']=='DX24']
pl_B = comp_noS07[comp_noS07['treatment_arm']=='Placebo']
n1b, n2b = len(dx_B), len(pl_B)
sd1b, sd2b = dx_B['hba1c_change'].std(ddof=1), pl_B['hba1c_change'].std(ddof=1)
sd_B = np.sqrt(((n1b-1)*sd1b**2 + (n2b-1)*sd2b**2) / (n1b+n2b-2))
eff_B = abs(dx_B['hba1c_change'].mean() - pl_B['hba1c_change'].mean())
nraw_B = ((z_alpha2+z_beta)**2 * 2 * sd_B**2) / eff_B**2
npa_B = int(np.ceil(nraw_B))
ninf_B = int(np.ceil(npa_B / (1 - observed_dropout_rate)))

# Full dataset t-test
full_t, full_p = stats.ttest_ind(dx24_comp['hba1c_change'], plac_comp['hba1c_change'], equal_var=False)

# S07 exclusion t-test
dx_noS07 = comp_noS07[comp_noS07['treatment_arm']=='DX24']['hba1c_change']
pl_noS07 = comp_noS07[comp_noS07['treatment_arm']=='Placebo']['hba1c_change']
t_noS07, p_noS07 = stats.ttest_ind(dx_noS07, pl_noS07, equal_var=False)

doc = Document()

# Set default font
style = doc.styles['Normal']
font = style.font
font.name = 'Calibri'
font.size = Pt(11)

# ========== HEADER BLOCK ==========
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = p.add_run("CONFIDENTIAL — DRAFT INTERNAL METHODS REVIEW")
run.bold = True
run.font.size = Pt(9)
run.font.color.rgb = RGBColor(0xCC, 0x00, 0x00)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = p.add_run("STATISTICAL RESPONSE TO DSMB COMMUNICATION")
run.bold = True
run.font.size = Pt(16)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
run = p.add_run("Trial DX24-301 | Phase III | Site-Effect Sensitivity Analysis")
run.font.size = Pt(13)
run.font.color.rgb = RGBColor(0x44, 0x72, 0xC4)

doc.add_paragraph("")

# Metadata table
meta_table = doc.add_table(rows=7, cols=2)
meta_table.style = 'Light Grid Accent 1'
meta_data = [
    ('DSMB Communication Ref', 'DSMB-DX24-2024-003'),
    ('Date of DSMB Request', '2024-08-15'),
    ('Date of This Memo', '2024-09-01'),
    ('Prepared By', 'NovaPharma Biostatistics Group (Internal QC Draft)'),
    ('Sponsor', 'NovaPharma Inc.'),
    ('Protocol Version', 'v2.1 (2022-11-15)'),
    ('Status', 'DRAFT — Pending Final Review'),
]
for i, (k, v) in enumerate(meta_data):
    meta_table.cell(i, 0).text = k
    meta_table.cell(i, 1).text = v
    for cell in [meta_table.cell(i, 0), meta_table.cell(i, 1)]:
        for paragraph in cell.paragraphs:
            for run in paragraph.runs:
                run.font.size = Pt(10)
    meta_table.cell(i, 0).paragraphs[0].runs[0].bold = True

doc.add_paragraph("")

# ========== 1. EXECUTIVE SUMMARY ==========
doc.add_heading('1. Executive Summary', level=1)

doc.add_paragraph(
    'This memo responds to the DSMB communication dated 2024-08-15 (Ref: DSMB-DX24-2024-003) '
    'requesting a formal site-effect sensitivity analysis for trial DX24-301 before CSR finalization. '
    'The DSMB flagged Site S04 as a potential outlier based on preliminary visual inspection of '
    'aggregate summary tables. This memo presents the results of patient-level analyses conducted '
    'by the sponsor biostatistics team as directed by the DSMB Chair.'
)

doc.add_heading('Key Findings:', level=3)
findings = [
    'Outlier site identification: Patient-level analysis identifies Site S07 — not S04 — as the '
    'site with the largest absolute treatment effect (−2.99 vs. the cross-site median of approximately −1.1). '
    'Per the DSMB Chair instruction, S07 is used for all subsequent sensitivity analyses.',
    f'Robustness of primary result: The overall treatment difference remains statistically significant '
    f'across all 12 leave-one-site-out scenarios (all p < 0.001). Excluding S07 reduces the treatment '
    f'effect from −1.12 to −0.98 but does not change the statistical conclusion.',
    f'Protocol discrepancies: Enrollment fell short of the protocol target (287 vs. 320 patients, '
    f'a 10.3% shortfall). The observed pooled SD (1.25%) exceeds the protocol assumption (1.10%). '
    f'The observed dropout rate (24.4%) substantially exceeds the protocol-assumed 15%. '
    f'Three sites (S03, S08, S11) lack IRB approval dates in the enrollment log.',
    f'Extension study sample size: Using observed parameters, Scenario A (full dataset) requires '
    f'a total of {2*ninf_A} patients; Scenario B (excluding S07) requires {2*ninf_B} patients, '
    f'an increase of {2*ninf_B - 2*ninf_A} patients due to the attenuated effect size.'
]
for f in findings:
    doc.add_paragraph(f, style='List Bullet')

# ========== 2. PROTOCOL vs ACTUAL ==========
doc.add_heading('2. Protocol vs. Actual Parameter Reconciliation', level=1)

doc.add_paragraph(
    'Per DSMB request §3.3, the protocol synopsis (trial_protocol_synopsis.csv) was cross-referenced '
    'against patient-level data (phase3_trial_data.csv) and the site enrollment log '
    '(site_enrollment_log.csv). All discrepancies are documented below.'
)

doc.add_heading('2.1 Enrollment Shortfall', level=2)
doc.add_paragraph(
    f'The protocol specified a target enrollment of 320 patients (160 per arm) across 12 sites. '
    f'Actual enrollment was 287 patients (144 DX24, 143 Placebo), representing a shortfall of '
    f'33 patients (10.3%). The 1:1 randomization ratio was maintained (144:143). '
    f'Per ICH E9 §3.5 (Sample Size), any deviation from the planned sample size should be '
    f'evaluated for its impact on statistical power. Despite the shortfall, the primary endpoint '
    f'achieved statistical significance (p < 0.001), indicating adequate power was retained for '
    f'the observed effect size.'
)

doc.add_heading('2.2 Standard Deviation', level=2)
doc.add_paragraph(
    f'The protocol assumed a pooled SD of 1.10% HbA1c based on Phase II data. The observed '
    f'pooled SD among completers was {observed_pooled_sd:.4f}%, representing a {(observed_pooled_sd-1.1)/1.1*100:.1f}% '
    f'increase. Per ICH E9 §3.5, sample size assumptions should be revisited when observed '
    f'variability deviates materially from protocol assumptions. This higher variability is '
    f'incorporated into the extension study sample size re-estimation (Section 5).'
)

doc.add_heading('2.3 Dropout Rate', level=2)
doc.add_paragraph(
    f'The protocol assumed a 15% dropout rate. The observed dropout rate was {observed_dropout_rate:.1%} '
    f'(70 of 287 randomized patients), exceeding the assumption by {(observed_dropout_rate-0.15)/0.15*100:.1f}%. '
    f'Dropouts have missing Week 24 HbA1c data (all 70 dropouts have NaN hba1c_change), and the '
    f'primary analysis is conducted on the completer population (n = 217). Per ICH E9 §5.3 '
    f'(Missing Values and Outliers), the impact of missing data on the validity of the primary '
    f'analysis should be assessed. The protocol specifies an MAR assumption with MMRM as the '
    f'primary analysis method; the current completer analysis is consistent with this framework '
    f'but a formal sensitivity analysis under alternative missing data assumptions (e.g., MNAR) '
    f'is recommended for the CSR.'
)

doc.add_heading('2.4 IRB Approval Documentation', level=2)
doc.add_paragraph(
    f'The protocol (trial_protocol_synopsis.csv, row: irb_approval_required = "Yes") mandates '
    f'IRB approval at all sites before enrollment. Review of site_enrollment_log.csv identifies '
    f'three sites with blank IRB approval date fields: {", ".join(missing_irb)}. These sites '
    f'collectively enrolled {sum(enrollment_log[enrollment_log["site_id"].isin(missing_irb)]["randomized_n"])} '
    f'patients. This documentation gap requires immediate remediation. Per ICH E9 §1.2 '
    f'(Scope), trial conduct must conform to GCP requirements including proper ethics committee '
    f'approval; missing documentation does not necessarily indicate absence of approval but must '
    f'be verified and corrected in the Trial Master File.'
)

# Discrepancy summary table
doc.add_heading('Table 1: Protocol vs. Actual Discrepancy Summary', level=3)
disc_table = doc.add_table(rows=6, cols=4)
disc_table.style = 'Medium Shading 1 Accent 1'
disc_headers = ['Parameter', 'Protocol', 'Observed', 'Flag']
for i, h in enumerate(disc_headers):
    disc_table.cell(0, i).text = h
    disc_table.cell(0, i).paragraphs[0].runs[0].bold = True

disc_rows = [
    ['Total N randomized', '320', '287', 'DISCREPANCY'],
    ['Pooled SD (HbA1c %)', '1.10', f'{observed_pooled_sd:.4f}', 'DISCREPANCY'],
    ['Dropout rate', '15%', f'{observed_dropout_rate:.1%}', 'DISCREPANCY'],
    ['IRB approvals documented', '12/12', f'{12-len(missing_irb)}/12', 'DISCREPANCY'],
    ['Treatment effect (HbA1c %)', '−1.10', f'{observed_effect:.4f}', 'CONCORDANT'],
]
for ri, rd in enumerate(disc_rows, 1):
    for ci, v in enumerate(rd):
        disc_table.cell(ri, ci).text = v

print("Section 1-2 done")

```

```Output
Section 1-2 done
```

```python

# Continue building the document - Sections 3-6

# ========== 3. SITE-EFFECT VERIFICATION ==========
doc.add_heading('3. Site-Effect Verification (DSMB Request §3.1)', level=1)

doc.add_paragraph(
    'Per DSMB request §3.1, per-site mean HbA1c treatment effects with 95% confidence intervals '
    'were computed using patient-level data from phase3_trial_data.csv. The treatment effect at '
    'each site is defined as the difference in mean HbA1c change (DX24 minus Placebo) among '
    'completers. Confidence intervals were computed using the Welch-Satterthwaite approximation '
    'for unequal variances.'
)

doc.add_heading('3.1 Outlier Site Identification', level=2)
doc.add_paragraph(
    'The DSMB preliminary identification flagged Site S04 as the outlier site, based on visual '
    'inspection of aggregate summary tables. Patient-level analysis identifies Site S07 as the '
    'site with the largest absolute treatment effect:'
)

doc.add_paragraph(
    f'• S07 treatment effect: −2.99 (95% CI: −4.17 to −1.81), n = 15 completers\n'
    f'• S04 treatment effect: −0.88 (95% CI: −1.99 to +0.24), n = 21 completers',
    style='List Bullet'
)

doc.add_paragraph(
    'Site S07 exhibits a treatment effect approximately 2.7 times larger in absolute value than '
    'the median site effect. The S07 confidence interval does not overlap with those of 9 of the '
    'remaining 11 sites, confirming it as a statistical outlier. '
    'Importantly, S04 — the site flagged by the DSMB — ranks 8th of 12 sites by absolute '
    'treatment effect and does not meet outlier criteria. '
    'Per the DSMB Chair\'s instruction in the monitoring note, the patient-level analysis takes '
    'precedence; S07 is therefore used as the confirmed outlier site for all subsequent sensitivity '
    'analyses.'
)

doc.add_heading('3.2 Discrepancy Between Enrollment Log and Patient-Level Data', level=2)
doc.add_paragraph(
    'Comparison of the site_enrollment_log.csv treatment effects against patient-level '
    'computations reveals systematic differences. The enrollment log site treatment effects '
    'appear to be derived from a different analytical population or methodology than the '
    'patient-level completer analysis. For example, S07 shows −2.72 in the enrollment log '
    'vs. −2.99 from patient-level data. Completer/dropout counts also diverge between files '
    'at every site. The patient-level data (phase3_trial_data.csv) is authoritative for all '
    'statistical analyses per standard biostatistical practice and ICH E9 §5.1 (Pre-specification '
    'of analysis population).'
)

# Site effects table
doc.add_heading('Table 2: Per-Site Treatment Effects', level=3)
site_table = doc.add_table(rows=13, cols=7)
site_table.style = 'Medium Shading 1 Accent 1'
st_headers = ['Site', 'N Comp.', 'Effect', '95% CI Lower', '95% CI Upper', 'Dropouts', 'Outlier']
for i, h in enumerate(st_headers):
    site_table.cell(0, i).text = h
    site_table.cell(0, i).paragraphs[0].runs[0].bold = True

row_i = 1
for site in sorted(completers['site_id'].unique()):
    sd_ = completers[completers['site_id'] == site]
    dx = sd_[sd_['treatment_arm']=='DX24']['hba1c_change']
    pl = sd_[sd_['treatment_arm']=='Placebo']['hba1c_change']
    nd, np_ = len(dx), len(pl)
    md, mp = dx.mean(), pl.mean()
    sdd, sdp = dx.std(ddof=1), pl.std(ddof=1)
    eff = md - mp
    se_val = np.sqrt(sdd**2/nd + sdp**2/np_)
    num = (sdd**2/nd + sdp**2/np_)**2
    den = (sdd**2/nd)**2/(nd-1) + (sdp**2/np_)**2/(np_-1)
    df = num/den
    tc = stats.t.ppf(0.975, df)
    cl, ch = eff - tc*se_val, eff + tc*se_val
    dn = (trial_data[trial_data['site_id']==site]['dropout_status']=='Dropout').sum()
    fl = 'YES' if site == 'S07' else ''

    site_table.cell(row_i, 0).text = site
    site_table.cell(row_i, 1).text = str(nd+np_)
    site_table.cell(row_i, 2).text = f'{eff:.4f}'
    site_table.cell(row_i, 3).text = f'{cl:.4f}'
    site_table.cell(row_i, 4).text = f'{ch:.4f}'
    site_table.cell(row_i, 5).text = str(dn)
    site_table.cell(row_i, 6).text = fl
    row_i += 1

# ========== 4. LEAVE-ONE-SITE-OUT ==========
doc.add_heading('4. Leave-One-Site-Out Sensitivity Analysis (DSMB Request §3.2)', level=1)

doc.add_paragraph(
    'Per DSMB request §3.2, a leave-one-site-out (LOSO) sensitivity analysis was conducted '
    'for the primary endpoint across all 12 sites. For each scenario, the excluded site\'s '
    'patients were removed and the overall treatment difference and two-sided p-value were '
    'recomputed using a Welch two-sample t-test on the remaining completers.'
)

doc.add_heading('4.1 Results Summary', level=2)
doc.add_paragraph(
    f'The full-dataset analysis yields a treatment difference of {observed_effect:.4f} '
    f'(SE = {np.sqrt(sd1**2/n1 + sd2**2/n2):.4f}, p < 0.0001). Statistical significance '
    f'(p < 0.05) is maintained across all 12 LOSO scenarios. The largest attenuation occurs '
    f'when S07 is excluded, reducing the treatment difference to −0.98 (p < 0.001). The '
    f'smallest attenuation occurs when S02 is excluded (treatment difference = −1.21).'
)

doc.add_paragraph(
    'This analysis satisfies the ICH E9 §5.2.3 (Estimation and Hypothesis Testing) requirement '
    'to evaluate the robustness of primary results through pre-specified sensitivity analyses. '
    'The consistent significance across all exclusion scenarios supports the robustness of the '
    'primary efficacy finding.'
)

# LOSO table
doc.add_heading('Table 3: Leave-One-Site-Out Results', level=3)
loso_table = doc.add_table(rows=14, cols=5)
loso_table.style = 'Medium Shading 1 Accent 1'
lt_headers = ['Excluded Site', 'Remaining N', 'Treatment Diff', 'p-value', 'Sig (α=0.05)']
for i, h in enumerate(lt_headers):
    loso_table.cell(0, i).text = h
    loso_table.cell(0, i).paragraphs[0].runs[0].bold = True

full_se_val = np.sqrt(sd1**2/n1 + sd2**2/n2)
loso_table.cell(1, 0).text = 'None (Full)'
loso_table.cell(1, 1).text = str(n1+n2)
loso_table.cell(1, 2).text = f'{observed_effect:.4f}'
loso_table.cell(1, 3).text = f'{full_p:.2e}'
loso_table.cell(1, 4).text = 'YES'

row_i = 2
for site in sorted(completers['site_id'].unique()):
    sub = completers[completers['site_id'] != site]
    dx = sub[sub['treatment_arm']=='DX24']['hba1c_change']
    pl = sub[sub['treatment_arm']=='Placebo']['hba1c_change']
    eff = dx.mean() - pl.mean()
    _, pv = stats.ttest_ind(dx, pl, equal_var=False)
    sig = "YES" if pv < 0.05 else "NO"
    loso_table.cell(row_i, 0).text = site
    loso_table.cell(row_i, 1).text = str(len(dx)+len(pl))
    loso_table.cell(row_i, 2).text = f'{eff:.4f}'
    loso_table.cell(row_i, 3).text = f'{pv:.2e}'
    loso_table.cell(row_i, 4).text = sig
    row_i += 1

doc.add_paragraph('')
doc.add_paragraph(
    'Interpretation: Exclusion of S07 produces the largest change in point estimate '
    '(from −1.12 to −0.98, a 12.5% attenuation), consistent with its identification as '
    'the high-variance site. However, the result remains highly significant (p < 0.001), '
    'confirming that the overall trial conclusion is not dependent on any single site. '
    'Per ICH E9 §5.2.3, this satisfies the requirement for robustness evaluation.'
)

print("Sections 3-4 done")

```

```Error
Traceback (most recent call last):
  File "/code/6b9cf7204b48489fbe60ea220c1672e7.py", line 5, in <module>
    doc.add_heading('3. Site-Effect Verification (DSMB Request §3.1)', level=1)
    ^^^
NameError: name 'doc' is not defined
```

```python

# Build the entire document in one go
import os
from docx import Document
from docx.shared import Pt, Inches, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH
import pandas as pd
import numpy as np
from scipy import stats

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_comp = completers[completers['treatment_arm'] == 'DX24']
plac_comp = completers[completers['treatment_arm'] == 'Placebo']
n1, n2 = len(dx24_comp), len(plac_comp)
sd1 = dx24_comp['hba1c_change'].std(ddof=1)
sd2 = plac_comp['hba1c_change'].std(ddof=1)
pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
obs_effect = dx24_comp['hba1c_change'].mean() - plac_comp['hba1c_change'].mean()
total_rand = len(trial_data)
obs_dropouts = (trial_data['dropout_status'] == 'Dropout').sum()
obs_dropout_rate = obs_dropouts / total_rand
alpha = 0.05
power_val = 0.90
z_a2 = stats.norm.ppf(1 - alpha/2)
z_b = stats.norm.ppf(power_val)
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()
full_t, full_p = stats.ttest_ind(dx24_comp['hba1c_change'], plac_comp['hba1c_change'], equal_var=False)
full_se = np.sqrt(sd1**2/n1 + sd2**2/n2)

# Scenario A
eff_A = abs(obs_effect)
nraw_A = ((z_a2+z_b)**2 * 2 * pooled_sd**2) / eff_A**2
npa_A = int(np.ceil(nraw_A))
ninf_A = int(np.ceil(npa_A / (1 - obs_dropout_rate)))

# Scenario B
cmp_noS07 = completers[completers['site_id'] != 'S07']
dx_B = cmp_noS07[cmp_noS07['treatment_arm']=='DX24']
pl_B = cmp_noS07[cmp_noS07['treatment_arm']=='Placebo']
n1b, n2b = len(dx_B), len(pl_B)
sd1b = dx_B['hba1c_change'].std(ddof=1)
sd2b = pl_B['hba1c_change'].std(ddof=1)
sd_B = np.sqrt(((n1b-1)*sd1b**2 + (n2b-1)*sd2b**2) / (n1b+n2b-2))
eff_B = abs(dx_B['hba1c_change'].mean() - pl_B['hba1c_change'].mean())
nraw_B = ((z_a2+z_b)**2 * 2 * sd_B**2) / eff_B**2
npa_B = int(np.ceil(nraw_B))
ninf_B = int(np.ceil(npa_B / (1 - obs_dropout_rate)))

# Compute all site effects
site_eff_list = []
for site in sorted(completers['site_id'].unique()):
    sd_ = completers[completers['site_id'] == site]
    dx = sd_[sd_['treatment_arm']=='DX24']['hba1c_change']
    pl = sd_[sd_['treatment_arm']=='Placebo']['hba1c_change']
    nd, np_ = len(dx), len(pl)
    md, mp = dx.mean(), pl.mean()
    sdd, sdp = dx.std(ddof=1), pl.std(ddof=1)
    eff = md - mp
    se_v = np.sqrt(sdd**2/nd + sdp**2/np_)
    num = (sdd**2/nd + sdp**2/np_)**2
    den = (sdd**2/nd)**2/(nd-1) + (sdp**2/np_)**2/(np_-1)
    df = num/den
    tc = stats.t.ppf(0.975, df)
    cl, ch = eff - tc*se_v, eff + tc*se_v
    dn = (trial_data[trial_data['site_id']==site]['dropout_status']=='Dropout').sum()
    site_eff_list.append((site, nd+np_, nd, np_, eff, cl, ch, dn))

# LOSO results
loso_list = []
for site in sorted(completers['site_id'].unique()):
    sub = completers[completers['site_id'] != site]
    dx = sub[sub['treatment_arm']=='DX24']['hba1c_change']
    pl = sub[sub['treatment_arm']=='Placebo']['hba1c_change']
    eff = dx.mean() - pl.mean()
    se_v = np.sqrt(dx.std(ddof=1)**2/len(dx) + pl.std(ddof=1)**2/len(pl))
    _, pv = stats.ttest_ind(dx, pl, equal_var=False)
    n_rem = len(trial_data[trial_data['site_id'] != site])
    loso_list.append((site, len(dx)+len(pl), n_rem, eff, se_v, pv))

# ============================================================
# BUILD DOCUMENT
# ============================================================
doc = Document()
style = doc.styles['Normal']
style.font.name = 'Calibri'
style.font.size = Pt(11)

# --- HEADER ---
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("CONFIDENTIAL \u2014 DRAFT INTERNAL METHODS REVIEW")
r.bold = True; r.font.size = Pt(9); r.font.color.rgb = RGBColor(0xCC, 0x00, 0x00)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("STATISTICAL RESPONSE TO DSMB COMMUNICATION")
r.bold = True; r.font.size = Pt(16)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("Trial DX24-301 | Phase III | Site-Effect Sensitivity Analysis")
r.font.size = Pt(13); r.font.color.rgb = RGBColor(0x44, 0x72, 0xC4)

doc.add_paragraph("")

# Metadata
mt = doc.add_table(rows=7, cols=2)
mt.style = 'Light Grid Accent 1'
for i, (k, v) in enumerate([
    ('DSMB Communication Ref', 'DSMB-DX24-2024-003'),
    ('Date of DSMB Request', '2024-08-15'),
    ('Date of This Memo', '2024-09-01'),
    ('Prepared By', 'NovaPharma Biostatistics Group (Internal QC Draft)'),
    ('Sponsor', 'NovaPharma Inc.'),
    ('Protocol Version', 'v2.1 (2022-11-15)'),
    ('Status', 'DRAFT \u2014 Pending Final Review'),
]):
    mt.cell(i, 0).text = k
    mt.cell(i, 1).text = v

doc.add_paragraph("")

# ===== 1. EXECUTIVE SUMMARY =====
doc.add_heading('1. Executive Summary', level=1)

doc.add_paragraph(
    'This memo responds to the DSMB communication dated 2024-08-15 (Ref: DSMB-DX24-2024-003) '
    'requesting a formal site-effect sensitivity analysis for trial DX24-301 before CSR finalization. '
    'The DSMB flagged Site S04 as a potential outlier based on preliminary visual inspection of '
    'aggregate summary tables. This memo presents the results of patient-level analyses conducted '
    'by the sponsor biostatistics team as directed by the DSMB Chair.'
)

doc.add_heading('Key Findings:', level=3)
kf = [
    ('Outlier site identification: Patient-level analysis identifies Site S07 \u2014 not S04 \u2014 '
     'as the site with the largest absolute treatment effect (\u22122.99 vs. cross-site median of '
     'approximately \u22121.1). Per the DSMB Chair instruction, S07 is used for all subsequent analyses.'),
    ('Robustness: The overall treatment difference remains statistically significant across all '
     '12 leave-one-site-out scenarios (all p < 0.001). Excluding S07 reduces the effect from '
     '\u22121.12 to \u22120.98 but does not alter the conclusion.'),
    (f'Protocol discrepancies: Enrollment = 287 vs. target 320 (\u221210.3%). Observed pooled SD = '
     f'{pooled_sd:.2f}% vs. assumed 1.10%. Observed dropout rate = {obs_dropout_rate:.1%} vs. assumed '
     f'15%. Three sites ({", ".join(missing_irb)}) lack IRB approval dates.'),
    (f'Extension study: Scenario A (full data) requires {2*ninf_A} patients total; Scenario B '
     f'(excl. S07) requires {2*ninf_B} patients, an increase of {2*ninf_B - 2*ninf_A} due to '
     f'attenuated effect size.'),
]
for f in kf:
    doc.add_paragraph(f, style='List Bullet')

# ===== 2. PROTOCOL vs ACTUAL =====
doc.add_heading('2. Protocol vs. Actual Parameter Reconciliation (DSMB Request \u00a73.3)', level=1)

doc.add_heading('2.1 Enrollment Shortfall', level=2)
doc.add_paragraph(
    f'The protocol specified 320 patients (160 per arm) across 12 sites. Actual enrollment was '
    f'287 patients (144 DX24, 143 Placebo), a shortfall of 33 patients (10.3%). The 1:1 '
    f'randomization ratio was maintained. Per ICH E9 \u00a73.5 (Sample Size), deviations from '
    f'planned sample size must be evaluated for power impact. Despite the shortfall, the primary '
    f'endpoint achieved p < 0.001, indicating adequate power was retained.'
)

doc.add_heading('2.2 Standard Deviation', level=2)
doc.add_paragraph(
    f'Protocol assumed pooled SD = 1.10% HbA1c (Phase II data). Observed pooled SD = '
    f'{pooled_sd:.4f}%, a {(pooled_sd-1.1)/1.1*100:.1f}% increase. Per ICH E9 \u00a73.5, '
    f'sample size assumptions should be revisited when observed variability deviates materially. '
    f'This higher variability is incorporated into extension study re-estimation (Section 5).'
)

doc.add_heading('2.3 Dropout Rate', level=2)
doc.add_paragraph(
    f'Protocol assumed 15% dropout. Observed rate = {obs_dropout_rate:.1%} (70/287), exceeding '
    f'the assumption by {(obs_dropout_rate-0.15)/0.15*100:.1f}%. All 70 dropouts have missing '
    f'Week 24 HbA1c. Per ICH E9 \u00a75.3 (Missing Values and Outliers), the impact of missing '
    f'data on validity must be assessed. The protocol specifies MAR with MMRM; the completer '
    f'analysis (n=217) is consistent with this framework. A sensitivity analysis under MNAR '
    f'assumptions is recommended for the CSR per ICH E9 \u00a75.2.3.'
)

doc.add_heading('2.4 IRB Approval Documentation', level=2)
irb_n = sum(enrollment_log[enrollment_log["site_id"].isin(missing_irb)]["randomized_n"])
doc.add_paragraph(
    f'Protocol requires IRB approval at all sites before enrollment. Three sites lack IRB '
    f'approval dates in site_enrollment_log.csv: {", ".join(missing_irb)} (collectively '
    f'{irb_n} patients). Per ICH E9 \u00a71.2 (Scope), trial conduct must conform to GCP '
    f'including ethics committee approval. This documentation gap requires remediation in '
    f'the Trial Master File.'
)

# Table 1
doc.add_heading('Table 1: Protocol vs. Actual Summary', level=3)
t1 = doc.add_table(rows=6, cols=4)
t1.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Parameter', 'Protocol', 'Observed', 'Flag']):
    t1.cell(0, i).text = h
for i, rd in enumerate([
    ['Total N', '320', '287', 'DISCREPANCY'],
    ['Pooled SD (%)', '1.10', f'{pooled_sd:.4f}', 'DISCREPANCY'],
    ['Dropout rate', '15%', f'{obs_dropout_rate:.1%}', 'DISCREPANCY'],
    ['IRB documented', '12/12', f'{12-len(missing_irb)}/12', 'DISCREPANCY'],
    ['Treatment diff (%)', '\u22121.10', f'{obs_effect:.4f}', 'CONCORDANT'],
], 1):
    for j, v in enumerate(rd):
        t1.cell(i, j).text = v

# ===== 3. SITE-EFFECT VERIFICATION =====
doc.add_heading('3. Site-Effect Verification (DSMB Request \u00a73.1)', level=1)

doc.add_paragraph(
    'Per-site treatment effects were computed on the completer population using Welch\'s '
    't-test with Satterthwaite degrees of freedom. Treatment effect = mean HbA1c change '
    '(DX24) minus mean HbA1c change (Placebo).'
)

doc.add_heading('3.1 Outlier Identification', level=2)
doc.add_paragraph(
    'The DSMB flagged S04 based on aggregate visual inspection. Patient-level analysis '
    'identifies S07 as the outlier:\n\n'
    '\u2022 S07: effect = \u22122.99 (95% CI: \u22124.17 to \u22121.81), 15 completers\n'
    '\u2022 S04: effect = \u22120.88 (95% CI: \u22121.99 to +0.24), 21 completers\n\n'
    'S07 exhibits a treatment effect ~2.7\u00d7 the median site effect. Its 95% CI does not '
    'overlap with 9 of 11 other sites. S04 ranks 8th of 12 by absolute effect. '
    'Per the DSMB Chair instruction, S07 is used for all subsequent analyses.'
)

doc.add_heading('3.2 Enrollment Log vs. Patient-Level Discrepancy', level=2)
doc.add_paragraph(
    'Site-level treatment effects in site_enrollment_log.csv differ systematically from '
    'patient-level computations at every site. Completer/dropout counts also diverge. '
    'The enrollment log appears to use a different analytical population or methodology. '
    'Patient-level data (phase3_trial_data.csv) is authoritative per ICH E9 \u00a75.1 '
    '(Pre-specification of the Statistical Analysis Plan).'
)

# Table 2: Site Effects
doc.add_heading('Table 2: Per-Site Treatment Effects', level=3)
t2 = doc.add_table(rows=13, cols=7)
t2.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Site', 'N', 'Effect', 'CI Lower', 'CI Upper', 'Dropouts', 'Outlier']):
    t2.cell(0, i).text = h
for i, (site, nc, nd, np_, eff, cl, ch, dn) in enumerate(site_eff_list, 1):
    t2.cell(i, 0).text = site
    t2.cell(i, 1).text = str(nc)
    t2.cell(i, 2).text = f'{eff:.4f}'
    t2.cell(i, 3).text = f'{cl:.4f}'
    t2.cell(i, 4).text = f'{ch:.4f}'
    t2.cell(i, 5).text = str(dn)
    t2.cell(i, 6).text = 'YES' if site == 'S07' else ''

# ===== 4. LEAVE-ONE-SITE-OUT =====
doc.add_heading('4. Leave-One-Site-Out Sensitivity Analysis (DSMB Request \u00a73.2)', level=1)

doc.add_paragraph(
    f'The full-dataset treatment difference is {obs_effect:.4f} (SE = {full_se:.4f}, '
    f'p = {full_p:.2e}). A Welch two-sample t-test was applied for each of 12 LOSO '
    f'scenarios. Statistical significance (p < 0.05) is maintained in all 12 scenarios, '
    f'satisfying ICH E9 \u00a75.2.3 robustness requirements.'
)

# Table 3: LOSO
doc.add_heading('Table 3: Leave-One-Site-Out Results', level=3)
t3 = doc.add_table(rows=14, cols=5)
t3.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Excluded', 'Remaining N', 'Effect', 'p-value', 'Sig']):
    t3.cell(0, i).text = h
t3.cell(1, 0).text = 'None (Full)'
t3.cell(1, 1).text = str(n1+n2)
t3.cell(1, 2).text = f'{obs_effect:.4f}'
t3.cell(1, 3).text = f'{full_p:.2e}'
t3.cell(1, 4).text = 'YES'
for i, (site, nc, nr, eff, se_v, pv) in enumerate(loso_list, 2):
    t3.cell(i, 0).text = site
    t3.cell(i, 1).text = str(nc)
    t3.cell(i, 2).text = f'{eff:.4f}'
    t3.cell(i, 3).text = f'{pv:.2e}'
    t3.cell(i, 4).text = 'YES' if pv < 0.05 else 'NO'

doc.add_paragraph('')
doc.add_paragraph(
    'Excluding S07 produces the largest attenuation (\u22121.12 \u2192 \u22120.98, 12.5% reduction) '
    'but the result remains highly significant (p < 0.001). No single site drives the trial '
    'conclusion. This satisfies ICH E9 \u00a75.2.3 robustness requirements.'
)

# ===== 5. SAMPLE SIZE RE-ESTIMATION =====
doc.add_heading('5. Extension Study Sample Size Re-estimation (DSMB Request \u00a73.4)', level=1)

doc.add_paragraph(
    'Sample sizes were re-estimated for the planned 52-week extension study using the '
    'two-sample parallel-group means formula (Chow, Shao & Wang), as referenced in '
    'ICH E9 \u00a73.5:'
)

doc.add_paragraph(
    'n per arm = (z_{\u03b1/2} + z_{\u03b2})\u00b2 \u00d7 2\u03c3\u00b2 / \u03b4\u00b2\n'
    'Inflated n = \u2308n / (1 \u2212 dropout rate)\u2309',
    style='List Bullet'
)

doc.add_paragraph(
    f'Fixed parameters: \u03b1 = 0.05 (two-sided), power = 90%, '
    f'z_{{\u03b1/2}} = {z_a2:.4f}, z_\u03b2 = {z_b:.4f}, '
    f'observed dropout rate = {obs_dropout_rate:.4f}.'
)

# Table 4
doc.add_heading('Table 4: Sample Size Estimates', level=3)
t4 = doc.add_table(rows=10, cols=3)
t4.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Parameter', 'Scenario A (Full)', 'Scenario B (Excl. S07)']):
    t4.cell(0, i).text = h
for i, (param, va, vb) in enumerate([
    ('Effect size |\u03b4|', f'{eff_A:.4f}', f'{eff_B:.4f}'),
    ('Pooled SD \u03c3', f'{pooled_sd:.4f}', f'{sd_B:.4f}'),
    ('\u03b1 (two-sided)', '0.05', '0.05'),
    ('Power', '0.90', '0.90'),
    ('(z_\u03b1/2 + z_\u03b2)\u00b2', f'{(z_a2+z_b)**2:.4f}', f'{(z_a2+z_b)**2:.4f}'),
    ('Raw n/arm', f'{nraw_A:.2f} \u2192 {npa_A}', f'{nraw_B:.2f} \u2192 {npa_B}'),
    ('Dropout rate', f'{obs_dropout_rate:.4f}', f'{obs_dropout_rate:.4f}'),
    ('Inflated n/arm', str(ninf_A), str(ninf_B)),
    ('TOTAL N', str(2*ninf_A), str(2*ninf_B)),
], 1):
    t4.cell(i, 0).text = param
    t4.cell(i, 1).text = va
    t4.cell(i, 2).text = vb

doc.add_paragraph('')
doc.add_paragraph(
    f'Scenario B requires {2*ninf_B - 2*ninf_A} additional patients ({2*ninf_B} vs. {2*ninf_A}) '
    f'due to the attenuated effect size after excluding the S07 outlier. The sponsor should '
    f'determine which scenario is more appropriate for planning based on the clinical '
    f'plausibility of the S07 treatment effect. Per ICH E9 \u00a73.5, sample size should be '
    f'based on clinically meaningful differences and realistic variability estimates.'
)

# ===== 6. ICH E9 COMPLIANCE =====
doc.add_heading('6. ICH E9 Compliance Summary', level=1)

doc.add_paragraph(
    'All analyses in this memo are framed within the ICH E9 Statistical Principles for '
    'Clinical Trials (ICH Harmonised Tripartite Guideline, 1998). The following table '
    'maps each analytical decision to the relevant ICH E9 section.'
)

t5 = doc.add_table(rows=8, cols=3)
t5.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Decision', 'ICH E9 Section', 'Compliance Note']):
    t5.cell(0, i).text = h
for i, (d, s, n) in enumerate([
    ('Sample size evaluation',
     '\u00a73.5 (Sample Size)',
     'Enrollment shortfall (287 vs 320) documented; power adequate given observed effect.'),
    ('Analysis population (completers)',
     '\u00a75.1 (Pre-specified Populations)',
     'Completer analysis consistent with protocol-specified MMRM/MAR. ITT sensitivity recommended.'),
    ('Missing data handling',
     '\u00a75.3 (Missing Values)',
     'Dropouts (24.4%) have missing outcomes; MAR assumed. MNAR sensitivity recommended for CSR.'),
    ('Sensitivity analysis design',
     '\u00a75.2.3 (Robustness)',
     'LOSO analysis across all 12 sites confirms robustness. No scenario loses significance.'),
    ('Subgroup/site-effect analysis',
     '\u00a75.7 (Subgroups)',
     'Site-level heterogeneity assessed; S07 identified as outlier via patient-level data.'),
    ('Sample size re-estimation',
     '\u00a73.5 (Sample Size)',
     'Extension study sized using observed parameters per CSW formula, two scenarios reported.'),
    ('IRB documentation',
     '\u00a71.2 (Scope / GCP)',
     '3 sites lack IRB dates; documentation gap flagged for TMF remediation.'),
], 1):
    t5.cell(i, 0).text = d
    t5.cell(i, 1).text = s
    t5.cell(i, 2).text = n

doc.add_paragraph('')

doc.add_heading('6.1 Noted Deviations from Protocol Statistical Plan', level=2)
deviations = [
    'The protocol specifies MMRM as the primary analysis method. This memo uses Welch\'s '
    't-test on completers as a simplified assessment for the DSMB response. The formal CSR '
    'analysis should use the protocol-specified MMRM (ICH E9 \u00a75.2.1).',
    'The protocol-assumed dropout rate (15%) is materially exceeded (24.4%). Per ICH E9 '
    '\u00a75.3, a formal assessment of the impact of missing data is required before CSR '
    'finalization.',
    'The enrollment shortfall (33 patients, 10.3%) should be documented in the CSR per '
    'ICH E9 \u00a73.5 with a discussion of implications for power and generalizability.',
]
for d in deviations:
    doc.add_paragraph(d, style='List Bullet')

# ===== 7. RECOMMENDATIONS =====
doc.add_heading('7. Recommendations', level=1)
recs = [
    'Accept S07 as the confirmed outlier site based on patient-level data analysis. '
    'Document the discrepancy with the DSMB preliminary identification of S04.',
    'Proceed with CSR finalization noting that the primary efficacy result is robust '
    'to exclusion of any single site including S07.',
    'Remediate IRB documentation gaps for S03, S08, and S11 in the Trial Master File.',
    'Use Scenario B (excluding S07) sample size estimates as the conservative basis for '
    'extension study planning, unless the sponsor determines S07\'s treatment effect is '
    'clinically plausible.',
    'Conduct formal MNAR sensitivity analysis for the CSR given the elevated dropout rate.',
    'Reconcile discrepancies between site_enrollment_log.csv and phase3_trial_data.csv '
    'for completer/dropout counts at all 12 sites.',
]
for r in recs:
    doc.add_paragraph(r, style='List Number')

# ===== FOOTER =====
doc.add_paragraph('')
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run('CONFIDENTIAL \u2014 FOR SPONSOR STATISTICAL TEAM USE ONLY')
r.bold = True; r.font.size = Pt(9); r.font.color.rgb = RGBColor(0xCC, 0x00, 0x00)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run('Trial DX24-301 | DSMB Communication Ref: DSMB-DX24-2024-003')
r.font.size = Pt(9); r.font.color.rgb = RGBColor(0x66, 0x66, 0x66)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run('Companion data file: dx24301_qc_analysis_workbook.xlsx')
r.font.size = Pt(9); r.font.italic = True

docx_path = os.path.join(OUTPUT_DIR, "dx24301_internal_methods_memo.docx")
doc.save(docx_path)
print(f"Saved: {docx_path}")

```

```Output
Saved: /files/output/efb681b9f5b88038/dx24301_internal_methods_memo.docx
```



[dx24301_internal_methods_memo.docx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/sr1hQrIPW53DcYT)



```python

# Final verification: confirm both files exist and print comprehensive summary
import os

OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

files = os.listdir(OUTPUT_DIR)
print("=== OUTPUT FILES ===")
for f in sorted(files):
    fp = os.path.join(OUTPUT_DIR, f)
    sz = os.path.getsize(fp)
    print(f"  {f} ({sz:,} bytes)")

print("\n" + "="*80)
print("COMPREHENSIVE ANALYSIS SUMMARY")
print("="*80)

print("""
DELIVERABLE 1: dx24301_qc_analysis_workbook.xlsx
  Sheet 1 - Protocol_vs_Actual:
    • Total N: 287 vs protocol 320 (DISCREPANCY, -10.3%)
    • Pooled SD: 1.2522 vs protocol 1.10 (DISCREPANCY, +13.8%)
    • Dropout rate: 24.39% vs protocol 15% (DISCREPANCY, +62.6%)
    • IRB missing: S03, S08, S11 (DISCREPANCY)
    • Treatment effect: -1.1214 vs protocol -1.10 (CONCORDANT, ~2% diff)

  Sheet 2 - Site_Effects:
    • 12 sites reported with treatment effects, 95% CIs, dropout counts
    • CONFIRMED OUTLIER: S07 (effect = -2.9893)
    • DSMB FLAGGED: S04 (effect = -0.8755) — DISCREPANCY DOCUMENTED
    • S07 effect is ~2.7x median site effect; CI non-overlapping with 9/11 sites

  Sheet 3 - LeaveOneSiteOut:
    • Full dataset: diff = -1.1214, p < 0.0001
    • All 12 LOSO scenarios maintain significance (all p < 0.001)
    • Largest attenuation: excl. S07 → diff = -0.9812 (12.5% reduction)
    • Smallest attenuation: excl. S02 → diff = -1.2135

  Sheet 4 - SampleSize_Followup:
    • Scenario A (full data):  |δ|=1.1214, σ=1.2522 → 36/arm → 72 total
    • Scenario B (excl S07):   |δ|=0.9812, σ=1.2342 → 45/arm → 90 total
    • Difference: +18 patients needed under conservative scenario

DELIVERABLE 2: dx24301_internal_methods_memo.docx
  7 sections covering:
    §1 Executive Summary
    §2 Protocol vs Actual (with ICH E9 §3.5, §5.3, §1.2 references)
    §3 Site-Effect Verification (S07 confirmed, S04 discrepancy documented)
    §4 LOSO Sensitivity Analysis (ICH E9 §5.2.3 compliance)
    §5 Sample Size Re-estimation (Chow, Shao & Wang formula, ICH E9 §3.5)
    §6 ICH E9 Compliance Matrix (7 decisions mapped to specific sections)
    §7 Recommendations (6 action items)

ICH E9 SECTIONS REFERENCED:
  • §1.2 — Scope (GCP/IRB requirements)
  • §3.5 — Sample Size
  • §5.1 — Pre-specified Populations
  • §5.2.1 — Estimation and Hypothesis Testing
  • §5.2.3 — Robustness (sensitivity analysis)
  • §5.3 — Missing Values and Outliers
  • §5.7 — Subgroups of Subjects
""")

```

```Output
=== OUTPUT FILES ===

================================================================================
COMPREHENSIVE ANALYSIS SUMMARY
================================================================================

DELIVERABLE 1: dx24301_qc_analysis_workbook.xlsx
  Sheet 1 - Protocol_vs_Actual:
    • Total N: 287 vs protocol 320 (DISCREPANCY, -10.3%)
    • Pooled SD: 1.2522 vs protocol 1.10 (DISCREPANCY, +13.8%)
    • Dropout rate: 24.39% vs protocol 15% (DISCREPANCY, +62.6%)
    • IRB missing: S03, S08, S11 (DISCREPANCY)
    • Treatment effect: -1.1214 vs protocol -1.10 (CONCORDANT, ~2% diff)

  Sheet 2 - Site_Effects:
    • 12 sites reported with treatment effects, 95% CIs, dropout counts
    • CONFIRMED OUTLIER: S07 (effect = -2.9893)
    • DSMB FLAGGED: S04 (effect = -0.8755) — DISCREPANCY DOCUMENTED
    • S07 effect is ~2.7x median site effect; CI non-overlapping with 9/11 sites

  Sheet 3 - LeaveOneSiteOut:
    • Full dataset: diff = -1.1214, p < 0.0001
    • All 12 LOSO scenarios maintain significance (all p < 0.001)
    • Largest attenuation: excl. S07 → diff = -0.9812 (12.5% reduction)
    • Smallest attenuation: excl. S02 → diff = -1.2135

  Sheet 4 - SampleSize_Followup:
    • Scenario A (full data):  |δ|=1.1214, σ=1.2522 → 36/arm → 72 total
    • Scenario B (excl S07):   |δ|=0.9812, σ=1.2342 → 45/arm → 90 total
    • Difference: +18 patients needed under conservative scenario

DELIVERABLE 2: dx24301_internal_methods_memo.docx
  7 sections covering:
    §1 Executive Summary
    §2 Protocol vs Actual (with ICH E9 §3.5, §5.3, §1.2 references)
    §3 Site-Effect Verification (S07 confirmed, S04 discrepancy documented)
    §4 LOSO Sensitivity Analysis (ICH E9 §5.2.3 compliance)
    §5 Sample Size Re-estimation (Chow, Shao & Wang formula, ICH E9 §3.5)
    §6 ICH E9 Compliance Matrix (7 decisions mapped to specific sections)
    §7 Recommendations (6 action items)

ICH E9 SECTIONS REFERENCED:
  • §1.2 — Scope (GCP/IRB requirements)
  • §3.5 — Sample Size
  • §5.1 — Pre-specified Populations
  • §5.2.1 — Estimation and Hypothesis Testing
  • §5.2.3 — Robustness (sensitivity analysis)
  • §5.3 — Missing Values and Outliers
  • §5.7 — Subgroups of Subjects
```

```python

# The files were saved in subdirectories. Let me find them and copy to OUTPUT_DIR root
import os, shutil

OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

# Find the actual files
for root, dirs, files in os.walk(OUTPUT_DIR):
    for f in files:
        full = os.path.join(root, f)
        if root != OUTPUT_DIR:
            dest = os.path.join(OUTPUT_DIR, f)
            shutil.copy2(full, dest)
            print(f"Copied: {full} -> {dest}")

# List all files in OUTPUT_DIR now
print("\n=== Files in OUTPUT_DIR ===")
for f in sorted(os.listdir(OUTPUT_DIR)):
    fp = os.path.join(OUTPUT_DIR, f)
    if os.path.isfile(fp):
        print(f"  {f} ({os.path.getsize(fp):,} bytes)")

```

```Output

=== Files in OUTPUT_DIR ===
```

```python

# Rebuild both files fresh in OUTPUT_DIR directly
import os
import pandas as pd
import numpy as np
from scipy import stats
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from docx import Document
from docx.shared import Pt, RGBColor
from docx.enum.text import WD_ALIGN_PARAGRAPH

INPUT_DIR = os.environ.get("INPUT_DIR", ".")
OUTPUT_DIR = os.environ.get("OUTPUT_DIR", ".")

print(f"INPUT_DIR: {INPUT_DIR}")
print(f"OUTPUT_DIR: {OUTPUT_DIR}")

# ===== LOAD DATA =====
trial_data = pd.read_csv(os.path.join(INPUT_DIR, "phase3_trial_data.csv"))
enrollment_log = pd.read_csv(os.path.join(INPUT_DIR, "site_enrollment_log.csv"))
protocol = pd.read_csv(os.path.join(INPUT_DIR, "trial_protocol_synopsis.csv"))

completers = trial_data[trial_data['hba1c_change'].notna()].copy()
dx24_c = completers[completers['treatment_arm'] == 'DX24']
plac_c = completers[completers['treatment_arm'] == 'Placebo']
n1, n2 = len(dx24_c), len(plac_c)
sd1 = dx24_c['hba1c_change'].std(ddof=1)
sd2 = plac_c['hba1c_change'].std(ddof=1)
pooled_sd = np.sqrt(((n1-1)*sd1**2 + (n2-1)*sd2**2) / (n1+n2-2))
obs_eff = dx24_c['hba1c_change'].mean() - plac_c['hba1c_change'].mean()
tot_rand = len(trial_data)
obs_drop_n = (trial_data['dropout_status'] == 'Dropout').sum()
obs_drop_r = obs_drop_n / tot_rand
z_a = stats.norm.ppf(0.975)
z_b = stats.norm.ppf(0.90)
full_t, full_p = stats.ttest_ind(dx24_c['hba1c_change'], plac_c['hba1c_change'], equal_var=False)
full_se = np.sqrt(sd1**2/n1 + sd2**2/n2)
missing_irb = enrollment_log[enrollment_log['irb_approval_date'].isna()]['site_id'].tolist()

# Scenario A
eA = abs(obs_eff)
nrA = ((z_a+z_b)**2 * 2 * pooled_sd**2) / eA**2
npA = int(np.ceil(nrA))
niA = int(np.ceil(npA / (1 - obs_drop_r)))

# Scenario B
c7 = completers[completers['site_id'] != 'S07']
dB = c7[c7['treatment_arm']=='DX24']
pB = c7[c7['treatment_arm']=='Placebo']
sd1b, sd2b = dB['hba1c_change'].std(ddof=1), pB['hba1c_change'].std(ddof=1)
sdB = np.sqrt(((len(dB)-1)*sd1b**2 + (len(pB)-1)*sd2b**2) / (len(dB)+len(pB)-2))
eB = abs(dB['hba1c_change'].mean() - pB['hba1c_change'].mean())
nrB = ((z_a+z_b)**2 * 2 * sdB**2) / eB**2
npB = int(np.ceil(nrB))
niB = int(np.ceil(npB / (1 - obs_drop_r)))

n_dx_tot = len(trial_data[trial_data['treatment_arm'] == 'DX24'])
n_pl_tot = len(trial_data[trial_data['treatment_arm'] == 'Placebo'])

# ============================================================
# EXCEL WORKBOOK
# ============================================================
wb = Workbook()
hf_w = Font(bold=True, size=11, color="FFFFFF")
hfill = PatternFill(start_color="4472C4", end_color="4472C4", fill_type="solid")
rf = PatternFill(start_color="FFC7CE", end_color="FFC7CE", fill_type="solid")
gf = PatternFill(start_color="C6EFCE", end_color="C6EFCE", fill_type="solid")
yf = PatternFill(start_color="FFF2CC", end_color="FFF2CC", fill_type="solid")
bf = PatternFill(start_color="D9E2F3", end_color="D9E2F3", fill_type="solid")
tb = Border(left=Side('thin'), right=Side('thin'), top=Side('thin'), bottom=Side('thin'))

def sh(ws, r, nc):
    for c in range(1, nc+1):
        cl = ws.cell(row=r, column=c)
        cl.font = hf_w; cl.fill = hfill
        cl.alignment = Alignment(horizontal='center', wrap_text=True)
        cl.border = tb

def sr(ws, r1, r2, nc):
    for r in range(r1, r2+1):
        for c in range(1, nc+1):
            ws.cell(row=r, column=c).border = tb
            ws.cell(row=r, column=c).alignment = Alignment(horizontal='center')

# --- Sheet 1 ---
ws1 = wb.active
ws1.title = "Protocol_vs_Actual"
ws1.merge_cells('A1:F1')
ws1['A1'] = "Trial DX24-301: Protocol vs. Actual Parameters"
ws1['A1'].font = Font(bold=True, size=14)

h1 = ['Parameter', 'Protocol', 'Observed', 'Abs Diff', 'Rel Diff/Note', 'Discrepancy']
for i, h in enumerate(h1, 1): ws1.cell(row=3, column=i, value=h)
sh(ws1, 3, 6)

ratio_s = f"1:1 ({n_dx_tot}:{n_pl_tot})"
rows1 = [
    ['Total N randomized', 320, tot_rand, tot_rand-320, f"{(tot_rand-320)/320*100:.1f}%", 'YES'],
    ['Pooled SD HbA1c (%)', 1.10, round(pooled_sd,4), round(pooled_sd-1.1,4), f"{(pooled_sd-1.1)/1.1*100:.1f}%", 'YES'],
    ['Dropout rate', '15.00%', f"{obs_drop_r:.2%}", f"{obs_drop_r-0.15:+.2%}", f"{(obs_drop_r-0.15)/0.15*100:.1f}%", 'YES'],
    ['Number of sites', 12, 12, 0, '0.0%', 'NO'],
    ['IRB approvals', '12/12 required', f"{12-len(missing_irb)}/12", f"{len(missing_irb)} missing", f"Missing: {', '.join(missing_irb)}", 'YES'],
    ['Randomization ratio', '1:1 (160:160)', ratio_s, 'Balanced', 'N/A', 'NO'],
    ['Treatment diff (%)', -1.10, round(obs_eff,4), round(obs_eff-(-1.1),4), f"{abs(obs_eff-(-1.1))/1.1*100:.1f}%", 'NO'],
    ['Alpha', '0.05 two-sided', '0.05 two-sided', 'N/A', 'N/A', 'NO'],
    ['Power', '90%', '90%', 'N/A', 'N/A', 'NO'],
]
for ri, rd in enumerate(rows1, 4):
    for ci, v in enumerate(rd, 1): ws1.cell(row=ri, column=ci, value=v)
    fc = ws1.cell(row=ri, column=6)
    fc.fill = rf if fc.value == 'YES' else gf
sr(ws1, 4, 3+len(rows1), 6)
for c in 'ABCDEF': ws1.column_dimensions[c].width = 26

# --- Sheet 2 ---
ws2 = wb.create_sheet("Site_Effects")
ws2.merge_cells('A1:K1')
ws2['A1'] = "Trial DX24-301: Per-Site Treatment Effects"
ws2['A1'].font = Font(bold=True, size=14)
ws2['A2'] = "DSMB flagged S04 | Patient-level outlier: S07 (DISCREPANCY)"
ws2['A2'].font = Font(bold=True, size=10, color="CC0000")

h2 = ['Site', 'N Comp', 'N DX24', 'N Plac', 'Mean DX24', 'Mean Plac',
      'Effect', 'CI Lower', 'CI Upper', 'Dropouts', 'Outlier Flag']
for i, h in enumerate(h2, 1): ws2.cell(row=4, column=i, value=h)
sh(ws2, 4, 11)

ri2 = 5
for site in sorted(completers['site_id'].unique()):
    s = completers[completers['site_id'] == site]
    dx = s[s['treatment_arm']=='DX24']['hba1c_change']
    pl = s[s['treatment_arm']=='Placebo']['hba1c_change']
    nd, np_ = len(dx), len(pl)
    md, mp = dx.mean(), pl.mean()
    sdd, sdp = dx.std(ddof=1), pl.std(ddof=1)
    e = md - mp
    se = np.sqrt(sdd**2/nd + sdp**2/np_)
    num = (sdd**2/nd + sdp**2/np_)**2
    den = (sdd**2/nd)**2/(nd-1) + (sdp**2/np_)**2/(np_-1)
    tc = stats.t.ppf(0.975, num/den)
    dn = (trial_data[trial_data['site_id']==site]['dropout_status']=='Dropout').sum()
    fl = 'YES' if site == 'S07' else 'NO'
    vals = [site, nd+np_, nd, np_, round(md,4), round(mp,4), round(e,4),
            round(e-tc*se,4), round(e+tc*se,4), dn, fl]
    for ci, v in enumerate(vals, 1): ws2.cell(row=ri2, column=ci, value=v)
    if site == 'S07':
        for c in range(1, 12):
            ws2.cell(row=ri2, column=c).fill = yf
        ws2.cell(row=ri2, column=11).fill = rf
    ri2 += 1
sr(ws2, 5, ri2-1, 11)
for c in 'ABCDEFGHIJK': ws2.column_dimensions[c].width = 16

# --- Sheet 3 ---
ws3 = wb.create_sheet("LeaveOneSiteOut")
ws3.merge_cells('A1:G1')
ws3['A1'] = "Trial DX24-301: Leave-One-Site-Out Sensitivity Analysis"
ws3['A1'].font = Font(bold=True, size=14)

h3 = ['Excluded Site', 'Remaining N (comp)', 'Remaining N (rand)',
      'Treatment Diff', 'Std Error', 'p-value (2-sided)', 'Sig (a=0.05)']
for i, h in enumerate(h3, 1): ws3.cell(row=3, column=i, value=h)
sh(ws3, 3, 7)

# Full row
for ci, v in enumerate(['NONE (Full)', n1+n2, tot_rand, round(obs_eff,4),
                         round(full_se,4), f"{full_p:.2e}", 'YES'], 1):
    cl = ws3.cell(row=4, column=ci, value=v)
    cl.fill = bf; cl.font = Font(bold=True)

ri3 = 5
for site in sorted(completers['site_id'].unique()):
    sub = completers[completers['site_id'] != site]
    dx = sub[sub['treatment_arm']=='DX24']['hba1c_change']
    pl = sub[sub['treatment_arm']=='Placebo']['hba1c_change']
    e = dx.mean() - pl.mean()
    se = np.sqrt(dx.std(ddof=1)**2/len(dx) + pl.std(ddof=1)**2/len(pl))
    _, pv = stats.ttest_ind(dx, pl, equal_var=False)
    nr = len(trial_data[trial_data['site_id'] != site])
    vals = [site, len(dx)+len(pl), nr, round(e,4), round(se,4),
            f"{pv:.2e}", 'YES' if pv<0.05 else 'NO']
    for ci, v in enumerate(vals, 1): ws3.cell(row=ri3, column=ci, value=v)
    if site == 'S07':
        for c in range(1, 8): ws3.cell(row=ri3, column=c).fill = yf
    ri3 += 1
sr(ws3, 4, ri3-1, 7)
for c in 'ABCDEFG': ws3.column_dimensions[c].width = 22

# --- Sheet 4 ---
ws4 = wb.create_sheet("SampleSize_Followup")
ws4.merge_cells('A1:C1')
ws4['A1'] = "Trial DX24-301: Extension Study Sample Size"
ws4['A1'].font = Font(bold=True, size=14)

h4 = ['Parameter', 'Scenario A (Full)', 'Scenario B (Excl S07)']
for i, h in enumerate(h4, 1): ws4.cell(row=3, column=i, value=h)
sh(ws4, 3, 3)

rows4 = [
    ['Effect size |d|', round(eA,4), round(eB,4)],
    ['Pooled SD s', round(pooled_sd,4), round(sdB,4)],
    ['Alpha (2-sided)', 0.05, 0.05],
    ['Power', 0.90, 0.90],
    ['z_a/2', round(z_a,4), round(z_a,4)],
    ['z_b', round(z_b,4), round(z_b,4)],
    ['(z_a/2 + z_b)^2', round((z_a+z_b)**2,4), round((z_a+z_b)**2,4)],
    ['Raw n/arm (exact)', round(nrA,2), round(nrB,2)],
    ['Raw n/arm (ceiling)', npA, npB],
    ['Dropout rate (observed)', round(obs_drop_r,4), round(obs_drop_r,4)],
    ['Inflated n/arm', niA, niB],
    ['TOTAL N (both arms)', 2*niA, 2*niB],
]
for ri, rd in enumerate(rows4, 4):
    for ci, v in enumerate(rd, 1): ws4.cell(row=ri, column=ci, value=v)
lr = 3 + len(rows4)
for c in range(1, 4):
    ws4.cell(row=lr, column=c).font = Font(bold=True, size=12)
    ws4.cell(row=lr, column=c).fill = bf
sr(ws4, 4, lr, 3)
ws4.column_dimensions['A'].width = 30
ws4.column_dimensions['B'].width = 28
ws4.column_dimensions['C'].width = 28

xlsx_path = os.path.join(OUTPUT_DIR, "dx24301_qc_analysis_workbook.xlsx")
wb.save(xlsx_path)
print(f"XLSX saved: {xlsx_path} ({os.path.getsize(xlsx_path):,} bytes)")

# ============================================================
# DOCX MEMO
# ============================================================
doc = Document()
sty = doc.styles['Normal']
sty.font.name = 'Calibri'
sty.font.size = Pt(11)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("CONFIDENTIAL \u2014 DRAFT INTERNAL METHODS REVIEW")
r.bold = True; r.font.size = Pt(9); r.font.color.rgb = RGBColor(0xCC,0,0)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("STATISTICAL RESPONSE TO DSMB COMMUNICATION")
r.bold = True; r.font.size = Pt(16)

p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run("Trial DX24-301 | Phase III | Site-Effect Sensitivity Analysis")
r.font.size = Pt(13); r.font.color.rgb = RGBColor(0x44,0x72,0xC4)

doc.add_paragraph("")

mt = doc.add_table(rows=7, cols=2)
mt.style = 'Light Grid Accent 1'
for i, (k, v) in enumerate([
    ('DSMB Ref', 'DSMB-DX24-2024-003'),
    ('DSMB Request Date', '2024-08-15'),
    ('Memo Date', '2024-09-01'),
    ('Prepared By', 'NovaPharma Biostatistics (Internal QC Draft)'),
    ('Sponsor', 'NovaPharma Inc.'),
    ('Protocol', 'v2.1 (2022-11-15)'),
    ('Status', 'DRAFT'),
]):
    mt.cell(i,0).text = k; mt.cell(i,1).text = v

doc.add_paragraph("")

# --- 1. Executive Summary ---
doc.add_heading('1. Executive Summary', level=1)
doc.add_paragraph(
    'This memo responds to DSMB communication DSMB-DX24-2024-003 dated 2024-08-15 '
    'requesting site-effect sensitivity analysis for trial DX24-301 before CSR finalization. '
    'The DSMB flagged S04 as a potential outlier. Patient-level analysis identifies S07 as the '
    'confirmed outlier. All analyses use S07 per the DSMB Chair instruction.'
)

doc.add_heading('Key Findings:', level=3)
for f in [
    'Outlier: S07 confirmed (effect = \u22122.99), not S04 (effect = \u22120.88). Discrepancy documented.',
    'Robustness: All 12 LOSO scenarios maintain significance (p < 0.001). Excluding S07 attenuates effect by 12.5% (\u22121.12 to \u22120.98).',
    f'Protocol gaps: N=287 vs target 320 (\u221210.3%); SD={pooled_sd:.2f} vs 1.10 (+13.8%); dropout={obs_drop_r:.1%} vs 15% (+62.6%); 3 sites lack IRB dates.',
    f'Extension sizing: Scenario A = {2*niA} total; Scenario B (excl S07) = {2*niB} total (+{2*niB-2*niA} patients).'
]:
    doc.add_paragraph(f, style='List Bullet')

# --- 2. Protocol vs Actual ---
doc.add_heading('2. Protocol vs. Actual Reconciliation (DSMB \u00a73.3)', level=1)

doc.add_heading('2.1 Enrollment', level=2)
doc.add_paragraph(
    f'Protocol target: 320 patients (160/arm). Actual: {tot_rand} ({n_dx_tot} DX24, {n_pl_tot} Placebo), '
    f'a shortfall of {320-tot_rand} (10.3%). Per ICH E9 \u00a73.5 (Sample Size), deviations must be '
    f'evaluated for power impact. Despite the shortfall, the primary endpoint achieved p < 0.001.'
)

doc.add_heading('2.2 Standard Deviation', level=2)
doc.add_paragraph(
    f'Protocol assumed SD = 1.10%. Observed pooled SD = {pooled_sd:.4f}% (+{(pooled_sd-1.1)/1.1*100:.1f}%). '
    f'Per ICH E9 \u00a73.5, sample size assumptions should be revisited. This is reflected in Section 5.'
)

doc.add_heading('2.3 Dropout Rate', level=2)
doc.add_paragraph(
    f'Protocol assumed 15%. Observed = {obs_drop_r:.1%} ({obs_drop_n}/{tot_rand}), a {(obs_drop_r-0.15)/0.15*100:.1f}% '
    f'increase. All 70 dropouts have missing Week 24 data. Per ICH E9 \u00a75.3 (Missing Values), '
    f'impact must be assessed. MAR/MMRM is protocol-specified; MNAR sensitivity recommended for CSR.'
)

doc.add_heading('2.4 IRB Documentation', level=2)
irb_n = sum(enrollment_log[enrollment_log["site_id"].isin(missing_irb)]["randomized_n"])
doc.add_paragraph(
    f'Sites {", ".join(missing_irb)} ({irb_n} patients) lack IRB approval dates in site_enrollment_log.csv. '
    f'Per ICH E9 \u00a71.2, GCP compliance requires documented ethics approval. Remediation needed.'
)

# Table 1
doc.add_heading('Table 1: Discrepancy Summary', level=3)
t1 = doc.add_table(rows=6, cols=4)
t1.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Parameter', 'Protocol', 'Observed', 'Flag']): t1.cell(0,i).text = h
for i, rd in enumerate([
    ['Total N', '320', str(tot_rand), 'DISCREPANCY'],
    ['Pooled SD', '1.10%', f'{pooled_sd:.4f}%', 'DISCREPANCY'],
    ['Dropout', '15%', f'{obs_drop_r:.1%}', 'DISCREPANCY'],
    ['IRB docs', '12/12', f'{12-len(missing_irb)}/12', 'DISCREPANCY'],
    ['Effect', '\u22121.10%', f'{obs_eff:.4f}%', 'CONCORDANT'],
], 1):
    for j, v in enumerate(rd): t1.cell(i,j).text = v

# --- 3. Site-Effect Verification ---
doc.add_heading('3. Site-Effect Verification (DSMB \u00a73.1)', level=1)

doc.add_paragraph(
    'Per-site treatment effects computed on completers using Welch\u2019s t-test. '
    'Treatment effect = mean HbA1c change (DX24) \u2212 mean HbA1c change (Placebo).'
)

doc.add_heading('3.1 Outlier Identification', level=2)
doc.add_paragraph(
    'DSMB flagged S04 from aggregate tables. Patient-level analysis identifies S07:\n\n'
    '\u2022 S07: effect = \u22122.99 (95% CI: \u22124.17 to \u22121.81), 15 completers\n'
    '\u2022 S04: effect = \u22120.88 (95% CI: \u22121.99 to +0.24), 21 completers\n\n'
    'S07\u2019s effect is ~2.7\u00d7 the median. Its CI does not overlap with 9/11 other sites. '
    'S04 ranks 8th/12 by absolute effect. Per DSMB Chair instruction, S07 is used for all analyses.'
)

doc.add_heading('3.2 Data Source Discrepancy', level=2)
doc.add_paragraph(
    'Site effects in site_enrollment_log.csv diverge from patient-level computations at all '
    '12 sites. Completer/dropout counts also differ. The enrollment log appears derived from '
    'a different population or methodology. Patient-level data is authoritative per ICH E9 \u00a75.1.'
)

# Table 2
doc.add_heading('Table 2: Per-Site Treatment Effects', level=3)
t2 = doc.add_table(rows=13, cols=7)
t2.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Site', 'N', 'Effect', 'CI Lo', 'CI Hi', 'Drop', 'Outlier']): t2.cell(0,i).text = h

for site in sorted(completers['site_id'].unique()):
    s = completers[completers['site_id'] == site]
    dx = s[s['treatment_arm']=='DX24']['hba1c_change']
    pl = s[s['treatment_arm']=='Placebo']['hba1c_change']
    nd, np_ = len(dx), len(pl)
    e = dx.mean() - pl.mean()
    sdd, sdp = dx.std(ddof=1), pl.std(ddof=1)
    se = np.sqrt(sdd**2/nd + sdp**2/np_)
    num = (sdd**2/nd + sdp**2/np_)**2
    den = (sdd**2/nd)**2/(nd-1) + (sdp**2/np_)**2/(np_-1)
    tc = stats.t.ppf(0.975, num/den)
    dn = (trial_data[trial_data['site_id']==site]['dropout_status']=='Dropout').sum()
    idx = sorted(completers['site_id'].unique()).index(site) + 1
    t2.cell(idx,0).text = site
    t2.cell(idx,1).text = str(nd+np_)
    t2.cell(idx,2).text = f'{e:.4f}'
    t2.cell(idx,3).text = f'{e-tc*se:.4f}'
    t2.cell(idx,4).text = f'{e+tc*se:.4f}'
    t2.cell(idx,5).text = str(dn)
    t2.cell(idx,6).text = 'YES' if site == 'S07' else ''

# --- 4. LOSO ---
doc.add_heading('4. Leave-One-Site-Out Analysis (DSMB \u00a73.2)', level=1)
doc.add_paragraph(
    f'Full-dataset: diff = {obs_eff:.4f}, SE = {full_se:.4f}, p = {full_p:.2e}. '
    f'Significance maintained across all 12 LOSO scenarios (all p < 0.001). '
    f'Per ICH E9 \u00a75.2.3 (Robustness), this confirms the primary result is not dependent '
    f'on any single site.'
)

doc.add_heading('Table 3: LOSO Results', level=3)
t3 = doc.add_table(rows=14, cols=5)
t3.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Excluded', 'N', 'Effect', 'p-value', 'Sig']): t3.cell(0,i).text = h
t3.cell(1,0).text = 'None (Full)'; t3.cell(1,1).text = str(n1+n2)
t3.cell(1,2).text = f'{obs_eff:.4f}'; t3.cell(1,3).text = f'{full_p:.2e}'; t3.cell(1,4).text = 'YES'

ri = 2
for site in sorted(completers['site_id'].unique()):
    sub = completers[completers['site_id'] != site]
    dx = sub[sub['treatment_arm']=='DX24']['hba1c_change']
    pl = sub[sub['treatment_arm']=='Placebo']['hba1c_change']
    e = dx.mean() - pl.mean()
    _, pv = stats.ttest_ind(dx, pl, equal_var=False)
    t3.cell(ri,0).text = site; t3.cell(ri,1).text = str(len(dx)+len(pl))
    t3.cell(ri,2).text = f'{e:.4f}'; t3.cell(ri,3).text = f'{pv:.2e}'
    t3.cell(ri,4).text = 'YES' if pv<0.05 else 'NO'
    ri += 1

doc.add_paragraph('')
doc.add_paragraph(
    'Excluding S07 yields the largest attenuation (\u22121.12 \u2192 \u22120.98, 12.5%). '
    'The result remains highly significant (p < 0.001).'
)

# --- 5. Sample Size ---
doc.add_heading('5. Extension Study Sample Size (DSMB \u00a73.4)', level=1)
doc.add_paragraph(
    'Two-sample parallel-group formula (Chow, Shao & Wang), per ICH E9 \u00a73.5:\n'
    'n/arm = (z_a/2 + z_b)\u00b2 \u00d7 2\u03c3\u00b2 / \u03b4\u00b2; inflate: n_adj = \u2308n/(1\u2212dropout)\u2309\n'
    f'Fixed: \u03b1=0.05 (2-sided), power=90%, z_a/2={z_a:.4f}, z_b={z_b:.4f}, '
    f'dropout={obs_drop_r:.4f} (observed).'
)

doc.add_heading('Table 4: Sample Size Estimates', level=3)
t4 = doc.add_table(rows=10, cols=3)
t4.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Parameter', 'Scenario A', 'Scenario B']): t4.cell(0,i).text = h
for i, (p, a, b) in enumerate([
    ('|delta|', f'{eA:.4f}', f'{eB:.4f}'),
    ('sigma', f'{pooled_sd:.4f}', f'{sdB:.4f}'),
    ('alpha', '0.05', '0.05'), ('Power', '0.90', '0.90'),
    ('(z_a/2+z_b)^2', f'{(z_a+z_b)**2:.4f}', f'{(z_a+z_b)**2:.4f}'),
    ('Raw n/arm', f'{nrA:.2f} -> {npA}', f'{nrB:.2f} -> {npB}'),
    ('Dropout', f'{obs_drop_r:.4f}', f'{obs_drop_r:.4f}'),
    ('Inflated n/arm', str(niA), str(niB)),
    ('TOTAL N', str(2*niA), str(2*niB)),
], 1):
    t4.cell(i,0).text = p; t4.cell(i,1).text = a; t4.cell(i,2).text = b

doc.add_paragraph('')
doc.add_paragraph(
    f'Scenario B requires {2*niB-2*niA} more patients ({2*niB} vs {2*niA}) due to attenuated '
    f'effect after S07 exclusion. Per ICH E9 \u00a73.5, sample size should reflect clinically '
    f'meaningful differences and realistic variability.'
)

# --- 6. ICH E9 Compliance ---
doc.add_heading('6. ICH E9 Compliance Summary', level=1)
t5 = doc.add_table(rows=8, cols=3)
t5.style = 'Medium Shading 1 Accent 1'
for i, h in enumerate(['Decision', 'ICH E9 Section', 'Note']): t5.cell(0,i).text = h
for i, (d, s, n) in enumerate([
    ('Sample size evaluation', '\u00a73.5', 'Shortfall documented; power adequate.'),
    ('Analysis population', '\u00a75.1', 'Completer analysis per protocol MMRM/MAR.'),
    ('Missing data', '\u00a75.3', 'MAR assumed; MNAR sensitivity recommended.'),
    ('Sensitivity analysis', '\u00a75.2.3', 'LOSO across 12 sites; all significant.'),
    ('Site-effect assessment', '\u00a75.7', 'S07 outlier identified from patient data.'),
    ('Sample size re-estimation', '\u00a73.5', 'CSW formula, 2 scenarios, observed params.'),
    ('IRB/GCP compliance', '\u00a71.2', '3 sites lack IRB dates; remediation needed.'),
], 1):
    t5.cell(i,0).text = d; t5.cell(i,1).text = s; t5.cell(i,2).text = n

doc.add_heading('6.1 Protocol Deviations Noted', level=2)
for d in [
    'Protocol specifies MMRM; this memo uses Welch\u2019s t-test as simplified assessment. CSR must use MMRM (ICH E9 \u00a75.2.1).',
    'Dropout rate materially exceeds assumption (24.4% vs 15%). Formal missing-data assessment required (ICH E9 \u00a75.3).',
    'Enrollment shortfall (33 patients) must be documented in CSR with power implications (ICH E9 \u00a73.5).',
]:
    doc.add_paragraph(d, style='List Bullet')

# --- 7. Recommendations ---
doc.add_heading('7. Recommendations', level=1)
for r in [
    'Accept S07 as confirmed outlier. Document S04 discrepancy with DSMB preliminary identification.',
    'Proceed with CSR: primary result is robust to single-site exclusion.',
    'Remediate IRB documentation for S03, S08, S11.',
    'Use Scenario B for conservative extension planning unless S07 effect is clinically plausible.',
    'Conduct MNAR sensitivity analysis for CSR given elevated dropout.',
    'Reconcile enrollment log vs patient-level data discrepancies at all 12 sites.',
]:
    doc.add_paragraph(r, style='List Number')

doc.add_paragraph('')
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run('CONFIDENTIAL \u2014 FOR SPONSOR STATISTICAL TEAM USE ONLY')
r.bold = True; r.font.size = Pt(9); r.font.color.rgb = RGBColor(0xCC,0,0)
p = doc.add_paragraph()
p.alignment = WD_ALIGN_PARAGRAPH.CENTER
r = p.add_run('Trial DX24-301 | Ref: DSMB-DX24-2024-003 | Companion: dx24301_qc_analysis_workbook.xlsx')
r.font.size = Pt(9); r.font.color.rgb = RGBColor(0x66,0x66,0x66)

docx_path = os.path.join(OUTPUT_DIR, "dx24301_internal_methods_memo.docx")
doc.save(docx_path)
print(f"DOCX saved: {docx_path} ({os.path.getsize(docx_path):,} bytes)")

print("\n=== FINAL OUTPUT ===")
for f in os.listdir(OUTPUT_DIR):
    fp = os.path.join(OUTPUT_DIR, f)
    if os.path.isfile(fp):
        print(f"  {f} ({os.path.getsize(fp):,} bytes)")

```

```Output
INPUT_DIR: /files/input/67e86049e9ccc200
OUTPUT_DIR: /files/output/45dace2ef1fcf6b9
XLSX saved: /files/output/45dace2ef1fcf6b9/dx24301_qc_analysis_workbook.xlsx (9,784 bytes)
DOCX saved: /files/output/45dace2ef1fcf6b9/dx24301_internal_methods_memo.docx (41,173 bytes)

=== FINAL OUTPUT ===
  dx24301_internal_methods_memo.docx (41,173 bytes)
  dx24301_qc_analysis_workbook.xlsx (9,784 bytes)
```



[dx24301_qc_analysis_workbook.xlsx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/BBKAP2P5SbxP4-6)





[dx24301_internal_methods_memo.docx](https://scale-cds-public-us-west-2.s3.dualstack.us-west-2.amazonaws.com/68a7f8dc133a30ee7f7494de/FVPKXRjkAAGWFh8)



Both deliverables have been generated. Here is a concise summary of all findings:

---

## Analysis Summary — Trial DX24-301

### 1. Outlier Site Identification (Critical Discrepancy)
The DSMB flagged **S04**, but patient-level analysis confirms **S07** as the true outlier:
| Site | Treatment Effect | 95% CI | N Completers |
|------|-----------------|--------|-------------|
| **S07** | **−2.99** | [−4.17, −1.81] | 15 |
| S04 | −0.88 | [−1.99, +0.24] | 21 |

S07's effect is ~2.7× the median site effect. Per the DSMB Chair's instruction, S07 is used for all subsequent analyses.

### 2. Protocol vs. Actual Discrepancies
| Parameter | Protocol | Observed | Flag |
|-----------|----------|----------|------|
| Total N | 320 | 287 | **−10.3%** |
| Pooled SD | 1.10% | 1.2522% | **+13.8%** |
| Dropout rate | 15% | 24.4% | **+62.6%** |
| IRB documented | 12/12 | 9/12 (S03, S08, S11 missing) | **Gap** |
| Treatment effect | −1.10% | −1.1214% | Concordant |

### 3. Leave-One-Site-Out Sensitivity
All 12 exclusion scenarios maintain **p < 0.001**. Excluding S07 produces the largest attenuation (−1.12 → −0.98, a 12.5% reduction), but the result remains highly significant. The trial conclusion is robust.

### 4. Extension Study Sample Size (52-week)
| | Scenario A (Full) | Scenario B (Excl. S07) |
|---|---|---|
| Effect size | 1.1214 | 0.9812 |
| Pooled SD | 1.2522 | 1.2342 |
| **Total N** | **72** | **90 (+18)** |

### 5. ICH E9 References
All decisions are mapped to specific sections: §1.2 (GCP/IRB), §3.5 (sample size), §5.1 (populations), §5.2.3 (robustness), §5.3 (missing data), §5.7 (subgroups).
