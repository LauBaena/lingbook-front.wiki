**# Quan anem a pujar novetats al repositori:**

## **OPCIÓ A (primera que provarem)**

git merge branca_test  (local) amb el master (local)

git push origin test_****

Després, anem a la branca master del repository i comprovem si ens diu que té pull request pendents

Si en té, les fem

_____________________________________________________

## **OPCIÓ B (Si, al fer git merge branca_local amb el master(local), ens diu Already up to date)**

git checkout master

git merge test_nuria

git pull https://github.com/LauBaena/lingbook-front.git

git merge test_nuria

git checkout test_nuria

git merge master

git push origin test_nuria

____________________________________

**Anem al repository, a la nostra branca i hauria de sortir: This branch is up to date with master**


#push
