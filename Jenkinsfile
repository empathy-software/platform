

def basePath = ""
def repo = ""
def buildString = ""
def branchId = ""
def url = ""
def branch = ""
def jobName = env.JOB_NAME
def jobBaseName = "${jobName}".split('/').last()
def backup = ""
def restore = ""
def subRepo = ""
def subRepoRepo = ""
def subRepoBranch = ""
def initDB = false
def noWWW = false
def liveURL = ""
def liveURL2 = ""
/** Comma-delimited extra storefront vhosts (merged into url2 / Next VIRTUAL_HOST). e.g. veil-ace-store.staging…,third-shop.staging… */
def extraHosts = ""
/** Optional Empathy WEB_ROOT override — single host, not CSV (e.g. cms-ace-store.staging.tubulr.com). */
def cmsHost = ""
/** Comma-delimited host→vendor map for the FE: host=slug,host2=slug2 */
def storefrontHostMap = ""
def webRoot = ""
def restart = "'[]'"
def rebuild = "'[]'"
def appContainer = "v8"
def workspace = ""
def hasComposeApp = true

/** Join CSV host lists; trim, drop empties, de-dupe (order preserved).
 *  Not a varargs closure — Jenkins CPS often drops String... args. */
def joinHosts = { String a, String b ->
    def seen = [] as Set
    def out = []
    [a, b].each { part ->
        "${part ?: ''}".split(',').each { raw ->
            def h = raw?.trim()
            if (h && !seen.contains(h)) {
                seen.add(h)
                out.add(h)
            }
        }
    }
    return out.join(',')
}


if (params.appContainer != null) {
    appContainer = params.appContainer
}

if (params.restartContainers != null) {
    def content = params.restartContainers.readLines().collect{"\\\"${it}\\\""}.join(', ');
    restart = "'[${ content }]'"
}
if (params.rebuildContainers != null) {
    def content = params.rebuildContainers.readLines().collect{"\\\"${it}\\\""}.join(', ');
    rebuild = "'[${ content }]'"
}

if (params.branch != null) {
    branch = params.branch
}

if (params.repo != null) {
    repo = params.repo
}

if (params.url != null) {
    url = params.url
}

if (params.buildString != null) {
    buildString = params.buildString
}

if (params.backup != null) {
    backup = params.backup
}

if (params.restore != null) {
    restore = params.restore
}

if (params.subRepo != null) {
     subRepo = params.subRepo
}

if (params.subRepoRepo != null) {
    subRepoRepo = params.subRepoRepo
}

if (params.subRepoBranch != null) {
    subRepoBranch = params.subRepoBranch
}

if (params.noWWW != null) {
    noWWW = params.noWWW
}

if (params.extraHosts != null) {
    extraHosts = "${params.extraHosts}".trim()
}

if (params.cmsHost != null) {
    cmsHost = "${params.cmsHost}".trim()
}

if (params.storefrontHostMap != null) {
    storefrontHostMap = "${params.storefrontHostMap}".trim()
}

def repoUrl = (repo ==~ /^(https?:\/\/|git@|ssh:\/\/).*/) ? repo : "ssh://mikewhiting.co/var/git/${repo}"

pipeline {
    agent any
    environment {
        ENVIRONMENT = 'test'
    }
    stages {
       stage("Assign workspace") {
            steps {
                script {
                    workspace = pwd()
                    echo "${workspace}"
                }

            }
        }
        stage("determine www") {
            steps {
                script {
                    // Primary shop host (+ optional apex twin when www.*).
                    if (!noWWW) {
                        liveURL = "www.${url}"
                        liveURL2 = "${url}"
                    } else {
                        liveURL = "${url}"
                        liveURL2 = ""
                    }
                    // N additional storefronts (veil-…, third-…, …) → ansible url2 CSV.
                    liveURL2 = joinHosts(liveURL2, extraHosts)

                    // Split FE/CMS sites: Empathy WEB_ROOT is the PHP host, not the shop host.
                    // Traditional PHP-only jobs keep liveURL unless cmsHost / extra storefronts are set.
                    if (cmsHost != "") {
                        webRoot = cmsHost
                    } else if (extraHosts != "" || storefrontHostMap != "") {
                        if (liveURL.startsWith("www.")) {
                            webRoot = "cms." + liveURL.substring(4)
                        } else {
                            webRoot = "cms-" + liveURL
                        }
                    } else {
                        webRoot = liveURL
                    }
                }
            }
        }
        stage("Echo restart") {
            steps {
                echo restart
            }
        }
        stage("Echo live url") {
            steps {
                echo "liveURL=${liveURL}"
                echo "liveURL2(extra storefronts)=${liveURL2}"
                echo "webRoot(cms)=${webRoot}"
                echo "storefrontHostMap=${storefrontHostMap}"
            }
        }
        stage("Echo path") {
            steps {
                echo "${basePath}"
            }
        }
        stage("BB build started") {
            steps {
                // get base path
                script {
                    basePath = sh (
                        script: "pwd",
                        returnStdout: true
                    ).trim()
                }
                // get branch id
                script {
                    branchId = sh (
                        script: 'printf %s ' + url + ' | md5sum | awk \'{print $1}\'',
                        returnStdout: true
                    ).trim()
                }
            }
        }
        stage("Determine initDB") {
            steps {
                script {
                    if (!fileExists("${basePath}/project/vendor")) {
                        initDB = true;
                    }
                }
            }
        }
        stage("Echo initDB") {
            steps {
                echo "${initDB}"
            }
        }
        stage("Main build") {
            steps {
                dir("${basePath}/project") {
                    git (
		                credentialsId: 'git',
                        url: repoUrl,
                        branch: branch
                    )
                }
            }
        }
	    stage("Sub Repo") {
            when {
                allOf {
                    expression { subRepo == true }
                }
            }
            steps {
                dir("${basePath}/project/sub") {
                    git (
                        credentialsId: 'git',
                        url: "ssh://mikewhiting.co/var/git/" + subRepoRepo,
                        branch: subRepoBranch
                    )
                }
            }
        }
        stage("Backup") {
            when {
                allOf {
                    expression { backup == true }
                }
            }
            steps {
                dir("${basePath}") {				
                    sh "perl ./backup.pm ${jobBaseName} ${url} save"
                }
            }
        }
        stage("Restore") {
            when {
                allOf {
                    expression { restore == true }
                }
            }
            steps {
                dir("${basePath}") {
                    sh "perl ./backup.pm ${jobBaseName} ${url} restore"
                }
            }
        }
        stage("Deploy to 'test' without using branch id") {
            when {
                allOf {
                    expression { backup == false }
                    expression { restore == false }
                }
            }
            steps {            
                dir("${basePath}/infra/test") {
                    script {
                        def parsedRebuild
                        if (rebuild?.trim()) {
                            try {
                                // If rebuild is something like '["go"]', parse it into a real List
                                parsedRebuild = new groovy.json.JsonSlurperClassic().parseText(rebuild)
                            } catch (Exception e) {
                                // Fallback for safety — treat any garbage as empty
                                parsedRebuild = []
                            }
                        } else {
                            parsedRebuild = []
                        }

                        def extra = [
                          app_container: appContainer ?: '',
                          url:          liveURL ?: '',
                          // CSV of extra brand hosts (nginx-proxy VIRTUAL_HOST list).
                          // Also passed as extra_hosts so infra/partials can merge even if
                          // url2 was wiped by noWWW in an older Jenkinsfile.
                          url2:         liveURL2 ?: '',
                          extra_hosts:  extraHosts ?: '',
                          // Optional explicit cms host for docker-partial / Empathy.
                          // Empty for traditional PHP sites so Ansible keeps the old url/url2 webroot fallback.
                          cms_url:      (cmsHost != "" || extraHosts != "" || storefrontHostMap != "") ? (webRoot ?: '') : '',
                          storefront_host_map: storefrontHostMap ?: '',
                          branch_type:  '',
                          build_type:   '',
                          branch_id:    branchId ?: '',
                          rebuild:      parsedRebuild,   // ✅ A real list here
                          workspace:    workspace
                        ]

                        echo "ansible extra_vars url2=${extra.url2} extra_hosts=${extra.extra_hosts}"
                        writeFile file: 'extra_vars.json',
                            text: groovy.json.JsonOutput.toJson(extra)
                    }
                    withCredentials([file(credentialsId: 'site-passfile', variable: 'VAULT_PASS_FILE')]) {
                        sh '''
                            set -eu
                            chmod 400 "$VAULT_PASS_FILE"
                            ansible-playbook ../deploy.yml \
                              --extra-vars @extra_vars.json \
                              --vault-password-file "$VAULT_PASS_FILE"
                        '''
                    }
                }
            }
        }
        stage("Record compose services") {
            when {
                allOf {
                    expression { backup == false }
                    expression { restore == false }
                }
            }
            steps {
                script {
                    if (fileExists("${basePath}/.compose-services")) {
                        def services = readFile("${basePath}/.compose-services").readLines().collect { it.trim() }.findAll { it }
                        hasComposeApp = services.contains("app")
                        echo "compose services=${services} hasApp=${hasComposeApp}"
                    } else {
                        hasComposeApp = true
                        echo "compose services file missing; assuming app service"
                    }
                }
            }
        }
        stage("Compile simple") {
            when {
                allOf {
                    expression { backup == false }
                    expression { restore == false }
                    expression { buildString.isEmpty() }
                    expression { hasComposeApp }
                }
            }
            steps {
                sh "docker exec -u www-data app-${branchId} ant"
            }
        }
        stage("Compile param") {
            when {
                allOf {
                    expression { backup == false }
                    expression { restore == false }
                    expression { !buildString.isEmpty() }
                    expression { hasComposeApp }
                }
            }
            steps {
                sh "docker exec -u www-data app-${branchId} ant -DbuildString ${buildString}"
            }
        }
        stage("restart containers") {
            when {
                allOf {
                    expression { restart != "[]" }
                    expression { restart != "'[]'" }
                    expression { backup == false }
                    expression { restore == false }
                }
            }
            steps {
                dir("${basePath}/infra/test") {
                    withCredentials([file(credentialsId: 'site-passfile', variable: 'VAULT_PASS_FILE')]) {
                        sh "chmod 400 \"\$VAULT_PASS_FILE\" && ENVIRONMENT=test ansible-playbook ../deploy-restart.yml --vault-password-file \"\$VAULT_PASS_FILE\" -e \"workspace=${workspace} variable_host=control branch_type= build_type= restart=${restart}\""
                    }
                }
            }
        }
        stage("Configure") {
            when {
                expression { hasComposeApp }
            }
            steps {
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_docroot /var/www/project"
                // WEB_ROOT = cms host (API / uploads / PayPal notify) on split FE sites,
                // otherwise the shop host.
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_webroot ${webRoot}"
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_publicdir \"\""
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --misc tpl_cache"
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_dbserver mysql"
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_dbuser root"
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --set_dbpass example"
            }
        }
        stage("init db data") {
            when {
                allOf {
                    expression { initDB == true }
                    expression { hasComposeApp }
                }
            }
            steps {
                sh "docker exec -u www-data app-${branchId} php ./vendor/bin/empathy --mysql populate"
            }
        }
    }
}
